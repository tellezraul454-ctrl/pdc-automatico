# PDC Automático — V3 móvil

Esta versión está preparada como **PWA**: se abre desde Chrome y puede instalarse en Android como una aplicación.

## Arquitectura

- `frontend/`: interfaz móvil instalable.
- `backend/`: servidor que mantiene la clave de OpenAI fuera del teléfono.
- La IA usa la Responses API y el modelo configurado por `OPENAI_MODEL` (por defecto `gpt-5.6-luna`).

## Configuración del backend

Variables de entorno:

```bash
OPENAI_API_KEY=tu_clave
OPENAI_MODEL=gpt-5.6-luna
```

Nunca pongas la clave dentro de `frontend/app.js`.

## Ejecutar backend

```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload
```

## Publicar

Publica `backend/` en un servidor HTTPS que soporte FastAPI/Docker y configura `OPENAI_API_KEY` como secreto/variable de entorno.

Después, en `frontend/app.js`, cambia:

```js
const API_URL = "https://TU-BACKEND.example.com";
```

por la URL HTTPS real del backend.

Luego publica `frontend/` en un hosting estático HTTPS.

## Instalar en Android

Abre la URL del frontend en Chrome. Si el navegador ofrece "Instalar aplicación", acepta. También puedes usar el menú de Chrome → "Añadir a pantalla de inicio", según la versión del navegador.

## Seguridad

La clave de OpenAI debe permanecer en el backend. No se debe introducir en el código de la app móvil.
