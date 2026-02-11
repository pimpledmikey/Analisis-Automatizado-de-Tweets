# Documentacion Tecnica - Analisis Automatizado de Tweets

## 1. Que hace el sistema

El sistema monitorea una hoja de Google Sheets donde se van cargando tweets de una empresa. Cuando aparece un tweet nuevo, automaticamente:

1. Lo manda a la API de OpenAI para clasificar si es positivo o negativo
2. Si es negativo, hace una segunda llamada a la API para generar un analisis con resumen, razones de la negatividad, nivel de severidad y una respuesta sugerida
3. Busca un GIF relacionado en la API de Giphy basado en la categoria del tweet
4. Manda un email al equipo con todo ese analisis y el GIF incluido
5. Guarda los resultados en una segunda pestana de la misma hoja

El punto central es la integracion directa con la API REST de OpenAI usando nodos HTTP Request de n8n. Esto tiene la ventaja de que funciona en cualquier version de n8n sin depender de nodos extra o plugins. Ademas, la integracion con Giphy le da un toque visual al email que lo hace mas entretenido de leer.


## 2. Diagrama del flujo

```
+----------------------------+
| Google Sheets Trigger      |
| (detecta nueva fila,       |
|  cada 1 minuto)            |
+-------------+--------------+
              |
              v
+----------------------------+
| Preparar Datos del Tweet   |
| (Set: tweet_text, author,  |
|  id, date)                 |
+-------------+--------------+
              |
              v
+----------------------------+
| HTTP Request a OpenAI      |
| POST /v1/chat/completions  |
| Modelo: gpt-4o-mini        |
| Temp: 0.1 | Max: 50 tokens |
+-------------+--------------+
              |
              v
+----------------------------+
| Parsear Clasificacion      |
| (Code JS: extrae           |
|  sentiment y score del     |
|  JSON de OpenAI)           |
+-------------+--------------+
              |
              v
+----------------------------+
| Es Negativo?               |
| sentiment == "NEGATIVO"    |
+------+---------------+-----+
       |               |
      SI               NO
       |               |
       v               v
+----------------+  +-------------------+
| HTTP Request   |  | Es Error?         |
| a OpenAI       |  | sentiment=="ERROR"|
| (analisis      |  +------+------+-----+
|  detallado)    |         |      |
| Temp: 0.3      |        SI     NO
| Max: 500 tok   |         |      |
+-------+--------+         v      v
        |           +-------+  +----------+
        v           | Email |  | Guardar  |
+----------------+  | error |  | positivo |
| Parsear        |  +-------+  | Sheets   |
| Analisis       |             +----------+
| (Code JS)      |
+-------+--------+
        |
        v
+----------------+
| Email con      |
| analisis       |
| completo       |
+-------+--------+
        |
        v
+----------------+
| Guardar en     |
| Google Sheets  |
| (Resultados)   |
+----------------+
```


## 3. Detalle de cada nodo

### 3.1 Trigger: Google Sheets

- Tipo: googleSheetsTrigger v1
- Evento: rowAdded
- Frecuencia: cada 1 minuto
- Hoja: pestana "Tweets"

Monitorea la hoja y cuando detecta una fila nueva, captura los datos y los manda al siguiente nodo. La hoja tiene que tener las columnas id, author, text y date.


### 3.2 Preparar Datos del Tweet (Set)

- Tipo: set v3.4

Extrae los 4 campos del tweet y los pone en variables con nombres limpios: tweet_text, tweet_author, tweet_id, tweet_date. Esto facilita referenciarlos en el resto del workflow.


### 3.3 LLM 1 - Clasificador de Sentimiento (HTTP Request)

- Tipo: httpRequest v4.2
- Metodo: POST
- URL: https://api.openai.com/v1/chat/completions
- Autenticacion: Header Auth (Authorization: Bearer sk-...)
- Body: JSON construido con JSON.stringify y expresiones de n8n

Este es uno de los nodos clave. En vez de usar un nodo especifico de OpenAI (que puede no estar instalado en todas las versiones de n8n), llamamos directamente a la API REST. El body se construye con una expresion que usa JSON.stringify, lo que tiene la ventaja de escapar correctamente caracteres especiales que pueda tener el texto del tweet.

El prompt del sistema le pide al modelo que clasifique como POSITIVO o NEGATIVO y que responda solo con JSON. Se usa response_format json_object para garantizar que la respuesta sea JSON parseable.

Parametros del modelo:
- gpt-4o-mini: mas economico que gpt-4o, pero suficientemente bueno para clasificacion binaria
- temperatura 0.1: lo mas bajo posible para que sea consistente
- max_tokens 50: la respuesta es corta, no necesitamos mas
- neverError: true en las opciones para que si la API falla, el flujo no se corte

Ejemplo de respuesta esperada:
```json
{"sentiment": "NEGATIVO", "score": 0.92}
```


### 3.4 Parsear Clasificacion (Code)

- Tipo: code v2
- Lenguaje: JavaScript

Este nodo recibe la respuesta cruda de la API de OpenAI y hace lo siguiente:

1. Verifica si hubo un error de API (campo error en la respuesta)
2. Extrae el contenido de choices[0].message.content
3. Intenta parsearlo como JSON
4. Si el JSON no es valido, busca las palabras POSITIVO o NEGATIVO en el texto como fallback
5. Si nada funciona, marca como ERROR
6. Combina el resultado con los datos originales del tweet (los trae del nodo Set usando $('Preparar Datos del Tweet').item.json)

La salida tiene estos campos:
- tweet_text, tweet_author, tweet_id, tweet_date: datos originales
- sentiment: POSITIVO, NEGATIVO o ERROR
- sentiment_score: numero de 0 a 1
- classification_raw: la respuesta tal cual vino de OpenAI
- processed_at: timestamp del procesamiento


### 3.5 Es Negativo? (If)

- Tipo: if v2.2
- Condicion: sentiment equals "NEGATIVO" (case insensitive)

Si es negativo, manda a la rama de analisis detallado. Si no, manda a verificar si hubo error.


### 3.6 LLM 2 - Analisis Detallado (HTTP Request)

- Tipo: httpRequest v4.2
- Mismo endpoint de OpenAI
- temperatura 0.3, max_tokens 500

Solo se ejecuta para tweets negativos. El prompt le pide al modelo que genere:

| Campo | Que es |
|-------|--------|
| summary | Resumen del tweet en 1-2 oraciones |
| reasons | Array con las razones del sentimiento negativo |
| severity | alta, media o baja |
| category | producto, servicio, precio, atencion u otro |
| suggested_response | Borrador de respuesta para el community manager |

Ejemplo:
```json
{
  "summary": "El cliente reporta que el producto llego danado y no recibio respuesta del soporte.",
  "reasons": [
    "Producto recibido en mal estado",
    "Falta de respuesta del servicio al cliente"
  ],
  "severity": "alta",
  "category": "producto",
  "suggested_response": "Hola, lamentamos mucho tu experiencia. Te enviamos un DM para gestionar el reemplazo inmediato."
}
```


### 3.7 Parsear Analisis Detallado (Code)

Mismo concepto que el parser del clasificador, pero extrae los campos del analisis. Tiene fallbacks por si alguno viene vacio o mal formateado.


### 3.8 Buscar GIF en Giphy (HTTP Request)

- Tipo: httpRequest v4.2
- Metodo: GET
- URL: https://api.giphy.com/v1/gifs/search
- Autenticacion: ninguna (la API Key va como query param)

Este nodo llama a la API publica de Giphy para buscar un GIF relacionado con la categoria del tweet negativo. Por ejemplo, si el tweet es sobre un problema de "servicio", busca "servicio fail" y devuelve GIFs relevantes.

Parametros:
- api_key: la API Key de Giphy (variable de entorno GIPHY_API_KEY)
- q: la categoria del analisis + " fail" (para que los GIFs sean relacionados)
- limit: 5 resultados
- rating: g (contenido seguro para trabajo)
- lang: es

Para la rama de tweets positivos, se usa un nodo similar pero con terminos de busqueda genericos como "happy thumbs up good news celebration" en vez de la categoria del tweet.

La API de Giphy es gratuita para uso no comercial y permite hasta 42 requests por hora con la key gratuita. Mas que suficiente para un proyecto academico.

Para obtener la API Key: https://developers.giphy.com/ -> Create an App -> API (no SDK).


### 3.9 Preparar GIF + Datos (Code)

- Tipo: code v2
- Lenguaje: JavaScript

Elige un GIF al azar de los resultados de Giphy (para que no sea siempre el mismo) y lo combina con todos los datos del analisis. Saca la URL de la imagen en tamaño fixed_height que es un buen balance entre calidad y peso.

Si Giphy no devuelve resultados (o falla), el campo gif_url queda vacio y el email se manda igual sin GIF.


### 3.10 Notificacion Email (Email Send)

- Tipo: emailSend v2.1
- Protoclo: SMTP
- Formato: HTML

Envia un email con diseno HTML que incluye el tweet original, la clasificacion, el resumen, las razones, la respuesta sugerida y un GIF de Giphy. Usa estilos CSS inline para que se vea bien en cualquier cliente de email.


### 3.11 y 3.12 Registrar en Google Sheets

Guardan los resultados en la pestana "Resultados". Para negativos guarda todo el analisis completo mas el GIF de Giphy. Para positivos guarda datos basicos mas el GIF positivo. Ambos registran las columnas gif_url y gif_title.


### 3.13 Es Error? (If)

Si el clasificador devolvio ERROR (porque la API fallo o la respuesta fue inesperada), manda a la notificacion de error. Si no, registra como positivo.


### 3.14 Notificacion de Error (Email Send)

Manda un email avisando que hubo un problema y que se necesita revision manual. Incluye el texto del tweet y la respuesta raw del modelo para poder debuggear.


### 3.15 Buscar GIF Positivo en Giphy (HTTP Request)

- Tipo: httpRequest v4.2
- Metodo: GET
- URL: https://api.giphy.com/v1/gifs/search
- Terminos de busqueda: "happy thumbs up good news celebration"

Cuando un tweet es positivo, este nodo busca un GIF celebratorio en Giphy. A diferencia del GIF negativo (que usa la categoria del analisis como termino de busqueda), aca se usan terminos genericos positivos. Esto le da un toque visual al registro y demuestra que la integracion con la API de Giphy funciona para ambas ramas del workflow.


### 3.16 Preparar GIF Positivo (Code)

- Tipo: code v2
- Lenguaje: JavaScript

Funciona igual que el nodo "Preparar GIF + Datos" de la rama negativa: elige un GIF al azar de los resultados de Giphy y lo combina con los datos del tweet que vienen del nodo "Parsear Clasificacion". La salida tiene todos los campos del tweet mas gif_url y gif_title, que luego se guardan en Google Sheets.


## 4. Conexion con APIs externas

### 4.1 OpenAI (GPT-4o-mini)

La conexion se hace via HTTP Request en vez de un nodo dedicado de OpenAI. Esto tiene varias ventajas:

- Funciona en cualquier version de n8n
- No depende de plugins o nodos community
- Da control total sobre los parametros de la API
- Se puede adaptar facilmente a otros modelos (Anthropic, Gemini, etc) cambiando la URL y el formato

La autenticacion se maneja con una credencial "Header Auth" en n8n:
- Name: Authorization
- Value: Bearer sk-tu-api-key

Esto agrega el header Authorization automaticamente a cada request.


### 4.2 Giphy

La API de Giphy se conecta con otro nodo HTTP Request, pero mas simple: es un GET con la API Key como query parameter (no necesita header auth).

- URL: https://api.giphy.com/v1/gifs/search
- La Key se pasa como parametro api_key
- El termino de busqueda combina la categoria del tweet + "fail" para obtener GIFs relevantes
- Se limita a 5 resultados con rating G (contenido seguro)

Para obtener la key gratis: developers.giphy.com -> Create App -> API.

El nodo siguiente (Preparar GIF + Datos) elige un GIF al azar de los resultados y toma la URL de images.fixed_height.url, que tiene buen tamanio para emails.


## 5. Manejo de errores

| Que puede fallar | Como se maneja |
|------------------|----------------|
| API de Giphy caida o sin resultados | neverError: true, el Code pone gif_url vacio. El email se manda sin GIF, Sheets se carga sin GIF |
| API de OpenAI caida o lenta | neverError: true en HTTP Request, el Code detecta el error |
| Respuesta no es JSON valido | El parser busca keywords como fallback |
| Respuesta inesperada (ni POSITIVO ni NEGATIVO) | Se marca como ERROR y se notifica por email |
| Error en el parsing del analisis | Try/catch con valores por defecto |
| Google Sheets no disponible | Error en logs de n8n |
| Credenciales vencidas | Se muestra en el panel de Executions |


## 6. Canal de notificacion: Email por SMTP

Se eligio email por SMTP porque:
- Es universal, todos tienen email
- Soporta HTML para diseño del mensaje
- Los emails quedan como registro
- No necesita bots ni apps externas

Configuracion en n8n:
1. Settings > Credentials > Add > SMTP
2. Para Gmail: host smtp.gmail.com, port 465, SSL activado
3. Se necesita una contrasena de aplicacion (no la contrasena normal)

Si se quisiera cambiar a Telegram o Slack, solo hay que reemplazar los nodos de Email por los de Telegram/Slack y configurar las credenciales correspondientes. El resto del workflow queda igual.


## 7. Consideraciones sobre los prompts

Los prompts estan disenados para minimizar la ambiguedad:

- El clasificador pide respuesta estricta y corta. Con temperatura baja y formato JSON forzado, las chances de que devuelva algo raro son minimas.

- El analizador tiene un prompt mas largo que describe exactamente los 5 campos que esperamos. La temperatura un poco mas alta le da margen para ser creativo con el resumen y la respuesta sugerida.

- Se evitan instrucciones vagas como "analiza el tweet". En cambio se especifica exactamente que formato, que campos y que restricciones tiene.

Para mas detalle sobre los prompts, las justificaciones y las limitaciones, ver el archivo prompts.txt.


---
Proyecto Final - Automatizacion con n8n y LLMs - Febrero 2026
