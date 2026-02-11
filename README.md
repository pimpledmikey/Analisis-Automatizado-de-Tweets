# Analisis Automatizado de Tweets con IA

## Que hace este proyecto

Es un sistema que analiza automaticamente el sentimiento de tweets usando n8n y la API de OpenAI. La idea es simple: tenemos una hoja de Google Sheets donde se van cargando tweets sobre un negocio. Cada vez que se agrega uno nuevo, el workflow lo detecta, le pide a un modelo de lenguaje (GPT-4o-mini) que lo clasifique como positivo o negativo, y si es negativo genera un analisis detallado con un resumen, las razones y hasta una respuesta sugerida para el equipo de community management. Todo eso llega por email automaticamente.

## Como funciona el flujo

```
Google Sheets (detecta nueva fila)
       |
       v
  Prepara los datos del tweet
       |
       v
  HTTP Request a OpenAI --> Clasifica POSITIVO/NEGATIVO
       |
       v
  Parsea el JSON de respuesta
       |
       v
  Es negativo? ---- SI ----> HTTP Request a OpenAI (analisis detallado)
       |                              |
       NO                             v
       |                     Parsea el analisis
       |                              |
       v                              v
  Es error? --- SI --> Email error   Giphy API (busca GIF negativo)
       |                              |
       NO                             v
       |                     Combina datos + GIF
       v                              |
  Giphy API (busca GIF positivo)      v
       |                     Email con analisis + GIF
       v                              |
  Combina datos + GIF positivo        v
       |                     Guarda en Google Sheets
       v                     (Resultados)
  Guarda en Google Sheets
  (Resultados)
```

Lo que lo hace interesante es que usa la API de OpenAI directamente con nodos HTTP Request. Esto evita depender de nodos especificos que pueden dar problemas de compatibilidad. Funciona perfecto en n8n Cloud sin instalar nada extra.

Ademas, se integra con la API de Giphy: para cada tweet negativo busca un GIF relacionado con la categoria de la queja y lo incluye en el email de notificacion. Para los tweets positivos tambien busca un GIF celebratorio que se registra junto con los datos en Google Sheets. Le agrega un toque visual al proyecto y muestra el uso de una segunda API externa.


## Requisitos

- Cuenta de n8n Cloud (https://app.n8n.cloud)
- Una cuenta de OpenAI con API Key (funciona con GPT-4o-mini)
- Cuenta de Google con acceso a la API de Google Sheets
- Una cuenta de email que soporte SMTP (Gmail funciona bien)
- API Key de Giphy (gratis en https://developers.giphy.com/)


## Paso a paso para importar y ejecutar

### 1. Importar el workflow

Entra a tu instancia de n8n Cloud (https://app.n8n.cloud).

Anda a Workflows, hace clic en "Import from file" y selecciona el archivo `workflow.json` de este proyecto. Todos los nodos se van a cargar con las conexiones ya hechas.

### 2. Configurar la credencial de OpenAI (Header Auth)

Esta es la parte clave que hace que la conexion con la API funcione:

1. En n8n, anda a Settings > Credentials > Add Credential
2. Busca "Header Auth"
3. Configura asi:
   - Name: `Authorization`
   - Value: `Bearer sk-tu-api-key-de-openai`
4. Guarda con el nombre: "OpenAI API"

La API Key la sacas de https://platform.openai.com/api-keys

Despues en los nodos "LLM 1" y "LLM 2" del workflow, selecciona esta credencial.

### 3. Configurar Google Sheets

En n8n Cloud la conexion con Google es directa, no necesitas crear credenciales en Google Cloud Console.

1. En n8n: Settings > Credentials > Add Credential
2. Busca "Google Sheets OAuth2 API"
3. Hace clic en "Sign in with Google" y autoriza tu cuenta
4. Listo, n8n Cloud maneja todo el OAuth por vos

Los nodos del workflow ya usan `{{ $vars.GOOGLE_SHEET_IDS }}` para referenciar la hoja, asi que con definir esa variable en el paso 6 alcanza.

### 4. Crear la hoja de calculo

Crea una hoja nueva en Google Sheets con dos pestanas:

Pestana "Tweets" (con estas columnas):

| id | author | text | date |
|----|--------|------|------|

Pestana "Resultados" (con estas columnas):

| tweet_id | tweet_author | tweet_text | tweet_date | sentiment | sentiment_score | summary | reasons | severity | category | suggested_response | processed_at | gif_url | gif_title |
|----------|-------------|------------|------------|-----------|-----------------|---------|---------|----------|----------|--------------------|-------------|---------|-----------|

Copia el ID de la hoja (esta en la URL entre /d/ y /edit).

### 5. Configurar SMTP (email)

En n8n: Settings > Credentials > Add > SMTP

Para Gmail:
- Host: smtp.gmail.com
- Port: 465
- SSL/TLS: activado
- User: tu email
- Password: una contrasena de aplicacion (no la contrasena normal de Gmail)

Para crear una contrasena de aplicacion: myaccount.google.com/apppasswords (necesitas tener verificacion en 2 pasos).

### 6. Variables

En n8n Cloud anda a Settings > Variables y crea estas (el workflow las referencia con `$vars.NOMBRE`):

| Variable | Que poner |
|----------|-----------|
| GOOGLE_SHEET_IDS | El ID de tu hoja de calculo |
| NOTIFICATION_EMAIL_FROM | Tu email desde donde se manda |
| NOTIFICATION_EMAIL_TO | El email que recibe las alertas |
| GIPHY_API_KEY | Tu API key de Giphy (la sacas gratis de developers.giphy.com) |

### 7. Activar

Activa el workflow con el toggle de arriba a la derecha. A partir de ahi, cada vez que agregues una fila en la pestana Tweets, se va a procesar automaticamente.


## Tweets de prueba

Para probar que todo funciona, agrega estas filas de a una en la pestana Tweets:

Tweet 1 (deberia dar NEGATIVO):
```
id: 101 | author: @maria_lopez | date: 2026-02-11
text: El producto llego roto y nadie en atencion al cliente me da una respuesta. Pesima experiencia de compra.
```

Tweet 2 (deberia dar POSITIVO):
```
id: 102 | author: @carlos_dev | date: 2026-02-11
text: Increible la velocidad de envio! Pedi ayer y hoy ya lo tengo en casa. 100% recomendado.
```

Tweet 3 (deberia dar NEGATIVO):
```
id: 103 | author: @ana_tech | date: 2026-02-11
text: Llevo 45 minutos en espera telefonica para un reclamo. Su servicio de atencion es el peor que he experimentado.
```

Tweet 4 (deberia dar NEGATIVO, sarcasmo):
```
id: 104 | author: @pedro_review | date: 2026-02-11
text: Genial, subieron los precios un 40% y la calidad bajo. Excelente forma de perder clientes.
```

Tweet 5 (deberia dar POSITIVO):
```
id: 105 | author: @lucia_happy | date: 2026-02-11
text: El soporte tecnico me resolvio el problema en 5 minutos. Muy profesionales, gracias!
```

Resultado esperado: los tweets 101, 103 y 104 deberian generar analisis detallado + email. Los tweets 102 y 105 solo se registran en Resultados. En la pestana Resultados de Google Sheets van a aparecer las 5 filas con la clasificacion.


## Estructura del proyecto

```
Entrega_final/
  workflow.json              --> El workflow para importar en n8n
  prompts.txt                --> Los prompts que usa cada LLM con justificacion
  README.md                  --> Este archivo
  documentacion_tecnica.md   --> Documentacion tecnica del sistema
  evidencias/                --> Capturas de pantalla de las pruebas
```


## Nodos del workflow

| Nodo | Tipo | Para que sirve |
|------|------|----------------|
| Trigger - Nueva Fila en Google Sheets | Google Sheets Trigger | Detecta filas nuevas cada minuto |
| Preparar Datos del Tweet | Set | Extrae y normaliza campos |
| LLM 1 - Clasificador de Sentimiento | HTTP Request (OpenAI API) | Clasifica POSITIVO/NEGATIVO |
| Parsear Clasificacion | Code (JS) | Parsea la respuesta JSON del modelo |
| Es Negativo? | If | Bifurca el flujo segun sentimiento |
| LLM 2 - Analisis Detallado | HTTP Request (OpenAI API) | Genera resumen, razones y respuesta |
| Parsear Analisis Detallado | Code (JS) | Parsea el analisis JSON |
| Buscar GIF en Giphy | HTTP Request (Giphy API) | Busca un GIF negativo relevante a la categoria |
| Preparar GIF + Datos | Code (JS) | Elige un GIF al azar y lo combina con el analisis |
| Notificacion Email | Email Send (SMTP) | Envia alerta con analisis + GIF |
| Buscar GIF Positivo en Giphy | HTTP Request (Giphy API) | Busca un GIF celebratorio para tweets positivos |
| Preparar GIF Positivo | Code (JS) | Elige un GIF al azar y lo combina con los datos del tweet |
| Registrar Negativo/Positivo | Google Sheets | Guarda resultados + GIF para historial |
| Es Error? | If | Detecta errores de clasificacion |
| Notificacion de Error | Email Send (SMTP) | Alerta cuando algo falla |


## Seguridad

- No se incluyen credenciales en ningun archivo
- Las API Keys se manejan con el sistema de credenciales de n8n
- Se usan variables de entorno para datos sensibles
- Los nodos Code tienen try/catch para no romper el flujo si algo falla
- La opcion "neverError" en los HTTP Request evita que un error de la API frene todo el workflow


## Preparar la entrega para Coderhouse

La profesora necesita estos archivos para aprobar la entrega. Verifica que esten todos antes de comprimir:

| Archivo | Formato | Que es |
|---------|---------|--------|
| README.md | .md | Este archivo, guia del proyecto |
| documentacion_tecnica.md | .md | Documentacion tecnica completa |
| prompts.txt | .txt | Los prompts de cada LLM con justificaciones |
| workflow.json | .json | El workflow para importar en n8n |
| evidencias/ | carpeta | Capturas de pantalla de las pruebas |
| README.pdf | .pdf | Este README exportado como PDF |

### Como generar el PDF

Abri el README.md en VS Code, hace clic derecho y "Open Preview". Desde ahi usa Cmd+P > Imprimir > Guardar como PDF. Tambien podes abrir el .md en Google Docs o Notion, pegarlo y exportar como PDF desde ahi.

Otra opcion rapida: abrilo en el navegador (GitHub lo renderiza bonito) y hacele Cmd+P > Guardar como PDF.

### Capturas que conviene incluir en evidencias/

1. El workflow completo abierto en n8n (que se vean todos los nodos)
2. Una ejecucion exitosa de un tweet negativo (el panel de Executions)
3. Una ejecucion exitosa de un tweet positivo
4. El email recibido con el analisis y el GIF
5. La hoja Resultados de Google Sheets con datos
6. Las variables configuradas en n8n (Settings > Variables)
7. Las credenciales creadas (sin mostrar las keys, solo los nombres)

### Armar el ZIP

```
cd ~/Downloads
zip -r Entrega_final.zip Entrega_final/ -x "*.DS_Store"
```

Verifica que el ZIP contenga: .pdf, .md, .txt, .json, evidencias/ y que no quede nada en privado ni faltando.


## Subir a GitHub como portafolio

Para tener el proyecto en tu GitHub y usarlo como portafolio:

### 1. Crear el repositorio

Anda a github.com > New Repository:
- Nombre: `analisis-tweets-n8n-llm`
- Descripcion: "Sistema automatizado de analisis de sentimiento de tweets con n8n, OpenAI y Giphy"
- Publico (para que se vea como portafolio)
- NO marques "Add README" (ya tenemos uno)

### 2. Subir los archivos

```bash
cd ~/Downloads/Entrega_final
git init
git add .
git commit -m "Proyecto final: analisis automatizado de tweets con n8n y LLMs"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/analisis-tweets-n8n-llm.git
git push -u origin main
```

Reemplaza `TU_USUARIO` con tu usuario de GitHub.

### 3. Agregar un .gitignore (opcional pero recomendado)

Antes del commit, crea un archivo `.gitignore` con:
```
.DS_Store
*.zip
```

### Que NO subir a GitHub

- Nunca subas API keys, contrasenas ni credenciales
- El workflow.json no contiene credenciales reales, asi que esta bien subirlo
- Las evidencias con capturas estan bien siempre que no muestren keys

Una vez subido, el README se va a ver renderizado en la pagina principal del repo. Queda como un buen proyecto de portafolio para mostrar automatizacion con IA.


## Cosas que se podrian agregar (ideas)

- Categoria NEUTRAL para tweets ambiguos
- Un dashboard que muestre metricas de positivos vs negativos por dia
- Notificacion tambien por Telegram o Slack
- Reintentos automaticos si la API de OpenAI falla
- Respuesta automatica a tweets positivos usando la API de Twitter
