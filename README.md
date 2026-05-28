# MediNotes Pro

MediNotes Pro es una aplicacion SaaS para profesionales de salud que convierte notas de consulta en documentacion util con ayuda de inteligencia artificial.

La aplicacion permite ingresar el nombre del paciente, la fecha de la consulta y las notas medicas. Luego genera una respuesta en streaming con tres secciones: resumen para el historial clinico, proximos pasos para el medico y un borrador de correo para el paciente en lenguaje claro.

## Caracteristicas

- Landing page enfocada en resumenes de consultas medicas.
- Autenticacion de usuarios con Clerk.
- Control de acceso por suscripcion usando el plan `premium_subscription`.
- Tabla de precios integrada con Clerk Billing.
- Formulario para notas de consulta con selector de fecha.
- Backend en FastAPI protegido con JWT de Clerk.
- Integracion con DeepSeek usando el SDK compatible de OpenAI.
- Respuestas en streaming con Server-Sent Events.
- Renderizado de resultados en Markdown.
- Estilos con Tailwind CSS.
- Exportacion estatica de Next.js (`output: "export"`).
- Contenedor Docker con build multi-estapa para despliegue.
- Manejo de errores HTTP mejorado en el frontend (401/403).
- Variable de entorno `NEXT_PUBLIC_API_URL` para configurar el endpoint.

## Stack Tecnologico

- Next.js 15
- React 19
- TypeScript
- Tailwind CSS 4
- Clerk
- FastAPI
- DeepSeek API
- OpenAI Python SDK
- React DatePicker
- React Markdown
- Server-Sent Events
- AWS (App Runner, ECS, EKS)

## Estructura Del Proyecto

```text
.
|-- api/
|   `-- index.py          # API FastAPI (usado en desarrollo local)
|   `-- server.py         # Punto de entrada para Docker/produccion
|-- public/               # Assets estaticos
|-- pages/
|   |-- _app.tsx          # Provider global de Clerk y estilos globales
|   |-- _document.tsx     # Documento HTML base
|   |-- index.tsx         # Landing page de MediNotes Pro
|   `-- product.tsx       # Formulario protegido para notas de consulta
|-- styles/
|   `-- globals.css       # Estilos globales y Markdown
|-- .dockerignore         # Archivos excluidos del contenedor
|-- Dockerfile            # Build multi-estapa para produccion
|-- next.config.ts        # Configuracion de Next.js (export estatica)
|-- package.json          # Dependencias y scripts frontend
`-- requirements.txt      # Dependencias Python backend
```

## Requisitos

Antes de ejecutar el proyecto necesitas tener instalado:

- Node.js 20 o superior
- npm
- Python 3.12 o superior
- Una cuenta de Clerk
- Una API key de DeepSeek
- Docker (opcional, para despliegue en contenedor)

## Variables De Entorno

Crea un archivo `.env` en la raiz del proyecto. No subas este archivo a GitHub.

```env
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=tu_clerk_publishable_key
CLERK_SECRET_KEY=tu_clerk_secret_key
CLERK_JWKS_URL=https://tu-dominio-clerk/.well-known/jwks.json

NEXT_PUBLIC_API_URL=https://tu-backend.com/api/consultation

DEEPSEEK_API_KEY=tu_deepseek_api_key
DEEPSEEK_MODEL=deepseek-v4-flash
```

Notas:

- `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` y `CLERK_SECRET_KEY` son usados por Clerk en Next.js.
- `CLERK_JWKS_URL` permite que FastAPI valide los JWT enviados desde el frontend.
- `NEXT_PUBLIC_API_URL` es opcional. Si no se define, el frontend usa `/api/consultation` (relativo). Configurarla para producción o cuando el backend no está en el mismo origen.
- `DEEPSEEK_API_KEY` es obligatoria para generar los resumenes.
- `DEEPSEEK_MODEL` es opcional. Si no se define, el backend usa `deepseek-v4-flash`.

## Instalacion

Instala las dependencias de Next.js:

```bash
npm install
```

Instala las dependencias de Python:

```bash
python -m venv .venv
```

En Windows:

```bash
.venv\Scripts\activate
pip install -r requirements.txt
```

En macOS o Linux:

```bash
source .venv/bin/activate
pip install -r requirements.txt
```

## Ejecucion Local

Ejecuta el backend FastAPI en el puerto 8000:

```bash
uvicorn api.index:app --reload --port 8000
```

En otra terminal, ejecuta el frontend:

```bash
npm run dev
```

Abre la aplicacion en:

```text
http://localhost:3000
```

Durante desarrollo, Next.js redirige las solicitudes de `/api` hacia:

```text
http://127.0.0.1:8000/api
```

## Scripts Disponibles

```bash
npm run dev
```

Inicia el servidor de desarrollo de Next.js.

```bash
npm run build
```

Genera la version de produccion.

```bash
npm run start
```

Ejecuta la aplicacion compilada.

```bash
npm run lint
```

Ejecuta ESLint.

## Flujo De Uso

1. El usuario entra a la landing page.
2. Inicia sesion con Clerk.
3. Si tiene el plan `premium_subscription`, puede acceder al formulario.
4. Ingresa nombre del paciente, fecha de consulta y notas medicas.
5. El frontend solicita un JWT de Clerk.
6. `pages/product.tsx` envia un `POST /api/consultation` con los datos de la consulta (configurable via `NEXT_PUBLIC_API_URL`).
7. FastAPI valida el JWT con Clerk.
8. El backend llama a DeepSeek y transmite la respuesta por SSE.
9. El frontend muestra el resultado en formato Markdown.

## Configuracion De Clerk

Para que el acceso premium funcione correctamente, configura en Clerk:

- Autenticacion de usuarios.
- Billing o planes de suscripcion.
- Un plan con el identificador `premium_subscription`.
- Las variables de entorno necesarias para Next.js.
- El JWKS URL usado por el backend.

En `pages/product.tsx`, el componente `Show` controla el acceso:

```tsx
<Show when={{ plan: 'premium_subscription' }} fallback={<SubscriptionFallback />}>
  <ConsultationForm />
</Show>
```

## Endpoint Principal

```http
POST /api/consultation
```

Tambien disponible como `POST /api` por compatibilidad.

Headers requeridos:

```http
Content-Type: application/json
Authorization: Bearer <clerk_jwt>
```

Body:

```json
{
  "patient_name": "Nombre del paciente",
  "date_of_visit": "2026-05-26",
  "notes": "Notas de la consulta medica..."
}
```

Respuesta:

- `text/event-stream`
- Eventos `data` con fragmentos del resumen generado por DeepSeek.
- Evento `done` al finalizar.
- Evento `app-error` si ocurre un error controlado.

## Salida Esperada

El modelo responde con tres secciones:

```markdown
### Resumen de la consulta para el historial del medico

### Proximos pasos para el medico

### Borrador de correo para el paciente en lenguaje claro
```

## Despliegue

El proyecto esta containerizado con Docker para desplegarse en AWS.

### Docker

El `Dockerfile` usa build multi-estapa:

1. Primera etapa: genera la exportacion estatica de Next.js.
2. Segunda etapa: sirve los archivos estaticos y el backend FastAPI desde un solo contenedor.

```bash
docker build -t medinotes-pro \
  --build-arg NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=tu_clave \
  .
```

El contenedor expone el puerto 8000. Configura `NEXT_PUBLIC_API_URL` apuntando al dominio donde se despliegue el contenedor.

### AWS App Runner

1. Construye la imagen y subela a Amazon ECR.
2. Crea un App Runner service usando la imagen de ECR.
3. Configura las variables de entorno en App Runner:
   - `CLERK_SECRET_KEY`
   - `CLERK_JWKS_URL`
   - `DEEPSEEK_API_KEY`
   - `DEEPSEEK_MODEL`
4. Configura `NEXT_PUBLIC_API_URL` con el dominio de App Runner.
5. Configura `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` como variable de build o directamente en la imagen.

## Seguridad

- No subas `.env` al repositorio.
- No expongas `DEEPSEEK_API_KEY`.
- No expongas `CLERK_SECRET_KEY`.
- Valida siempre las solicitudes al backend usando JWT.
- Manten las claves configuradas solo en variables de entorno.
- Asegurate de que `.dockerignore` excluya archivos sensibles antes del build.
- Revisa las politicas de privacidad y cumplimiento aplicables antes de usar datos reales de pacientes.

## Estado Del Proyecto

Este proyecto esta en fase inicial funcional. Actualmente incluye autenticacion, suscripcion premium, formulario de notas medicas, generacion de resumenes con DeepSeek y streaming desde el backend.

## Licencia

Este proyecto esta disponible bajo la licencia MIT. Puedes usarlo, modificarlo y distribuirlo libremente, manteniendo el aviso de licencia correspondiente.
