# Barber Check-In

[![CI](https://github.com/sunoldev/barberia/actions/workflows/ci.yml/badge.svg)](https://github.com/sunoldev/barberia/actions/workflows/ci.yml)

Sistema de recepción y registro de clientes para barberías. Este MVP permite registrar visitas, identificar clientes y mantener un flujo de check-in conectado a una API.

## Funcionalidades

- Registro de datos de contacto del cliente.
- Identificación de clientes nuevos y recurrentes.
- Registro de visitas con cita o sin cita.
- Captura del canal por el que conoció la barbería.
- Validación de datos en frontend y backend.
- Búsqueda de clientes por teléfono.
- Creación o actualización de clientes.
- Check-in con estado inicial `waiting`.
- Endpoint de salud `/health`.

## Arquitectura

- **Frontend:** Angular.
- **Backend:** Python y FastAPI.
- **Datos y servicios:** Supabase.
- **Despliegue documentado:** Cloudflare Pages y Render.

## Configuración

### Supabase

Ejecuta `supabase_schema.sql` desde el SQL Editor del proyecto.

### Backend

```bash
cd backend
python -m venv .venv
```

Activa el entorno e instala las dependencias:

```bash
# Windows
.venv\\Scripts\\activate

# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
cp .env.example .env
```

Completa las variables de entorno y arranca FastAPI:

```bash
uvicorn app.main:app --reload --port 8000
```

### Frontend

Desde el directorio del frontend:

```bash
npm install
npm start
```

Revisa los archivos de entorno para configurar la URL real de la API.

## Seguridad antes de producción

- Mantén la clave `service_role` exclusivamente en el backend.
- Nunca incluyas secretos en Angular ni en archivos versionados.
- Usa variables protegidas en el hosting.
- Configura CORS, límites de solicitudes y reglas de acceso.
- Si una clave privada real estuvo publicada, rótala en Supabase y actualiza los secretos del servidor.

Proyecto de **SunolDev**, dentro del trabajo de soluciones tecnológicas de **Four Box**.