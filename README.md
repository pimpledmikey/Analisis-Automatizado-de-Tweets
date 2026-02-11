# Analisis Automatizado de Tweets con IA

Proyecto final para Coderhouse. Arme un workflow en n8n que analiza tweets automaticamente usando la API de OpenAI (GPT-4o-mini). Cuando alguien carga un tweet en una hoja de Google Sheets, el sistema lo clasifica como positivo o negativo. Si es negativo, genera un analisis completo con resumen, razones, nivel de severidad y una respuesta sugerida para el community manager, y lo manda todo por email.

Tambien integre la API de Giphy para buscar un GIF relacionado con cada tweet (negativo o positivo) y adjuntarlo en el email y en el registro de Google Sheets.


## Flujo general

```
Google Sheets (nueva fila) --> Preparar datos --> OpenAI (clasifica sentimiento)
    --> Parsear respuesta --> Es negativo?
        SI --> OpenAI (analisis detallado) --> Giphy (GIF) --> Email + Sheets
        NO --> Es error?
            SI --> Email de error
            NO --> Giphy (GIF positivo) --> Sheets
```


## Tecnologias

- n8n Cloud (v2.7.4)
- OpenAI API (GPT-4o-mini) via HTTP Request
- Giphy API
- Google Sheets (trigger + registro)
- SMTP (Gmail)


## Estructura de archivos

```
Entrega_final/
  workflow.json             --> Workflow para importar en n8n
  prompts.txt               --> Prompts + justificacion de parametros
  README.md                 --> Este archivo
  documentacion_tecnica.md  --> Documentacion tecnica detallada
  evidencias/               --> Capturas de pantalla
```


## Como usarlo

1. Importar `workflow.json` en n8n Cloud (Workflows > Import from file)
2. Crear las credenciales:
   - **Header Auth** para OpenAI (Name: `Authorization`, Value: `Bearer sk-tu-key`)
   - **Google Sheets OAuth2** (Sign in with Google)
   - **SMTP** para Gmail (smtp.gmail.com, port 465, SSL, contrasena de app)
3. Crear una hoja en Google Sheets con dos pestanas:
   - **Tweets**: columnas `id`, `author`, `text`, `date`
   - **Resultados**: columnas `tweet_id`, `tweet_author`, `tweet_text`, `tweet_date`, `sentiment`, `sentiment_score`, `summary`, `reasons`, `severity`, `category`, `suggested_response`, `processed_at`, `gif_url`, `gif_title`
4. Configurar variables en Settings > Variables:
   - `GOOGLE_SHEET_IDS` - ID de la hoja (entre /d/ y /edit en la URL)
   - `NOTIFICATION_EMAIL_FROM` - email que envia
   - `NOTIFICATION_EMAIL_TO` - email que recibe las alertas
   - `GIPHY_API_KEY` - key gratis de developers.giphy.com
5. Activar el workflow y cargar tweets en la pestana Tweets


## Tweets de prueba

| id | author | text | Esperado |
|----|--------|------|----------|
| 101 | @maria_lopez | El producto llego roto y nadie me da respuesta. Pesima experiencia. | NEGATIVO |
| 102 | @carlos_dev | Increible la velocidad de envio! Pedi ayer y hoy ya lo tengo. 100% recomendado. | POSITIVO |
| 103 | @ana_tech | Llevo 45 minutos en espera telefonica para un reclamo. El peor servicio. | NEGATIVO |
| 104 | @pedro_review | Genial, subieron los precios un 40% y la calidad bajo. Excelente forma de perder clientes. | NEGATIVO |
| 105 | @lucia_happy | El soporte me resolvio el problema en 5 minutos. Muy profesionales! | POSITIVO |


## Nodos del workflow (17 total)

| Nodo | Tipo | Funcion |
|------|------|---------|
| Trigger | Google Sheets Trigger | Detecta filas nuevas cada minuto |
| Preparar Datos | Set | Extrae campos del tweet |
| LLM 1 | HTTP Request (OpenAI) | Clasifica sentimiento |
| Parsear Clasificacion | Code (JS) | Parsea respuesta JSON |
| Es Negativo? | If | Bifurca el flujo |
| LLM 2 | HTTP Request (OpenAI) | Analisis detallado del negativo |
| Parsear Analisis | Code (JS) | Parsea el analisis |
| Buscar GIF | HTTP Request (Giphy) | GIF segun categoria |
| Preparar GIF + Datos | Code (JS) | Combina analisis + GIF |
| Email Negativo | Email Send (SMTP) | Alerta con analisis completo |
| Registrar Negativo | Google Sheets | Guarda en Resultados |
| Es Error? | If | Detecta errores de API |
| Email Error | Email Send (SMTP) | Alerta de error |
| Buscar GIF Positivo | HTTP Request (Giphy) | GIF celebratorio |
| Preparar GIF Positivo | Code (JS) | Combina tweet + GIF |
| Registrar Positivo | Google Sheets | Guarda en Resultados |
| Nota Adhesiva | Sticky Note | Info del workflow |


## Seguridad

- Las API Keys van en el sistema de credenciales de n8n, no en el codigo
- Variables de entorno para datos sensibles
- try/catch en los nodos Code
- neverError en los HTTP Request para que no se corte el flujo


## Repositorio

https://github.com/pimpledmikey/Analisis-Automatizado-de-Tweets


## Posibles mejoras

- Agregar categoria NEUTRAL
- Dashboard con metricas por dia
- Notificacion por Telegram o Slack
- Reintentos automaticos si la API falla