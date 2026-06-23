# API Gateway WhatsApp

Este es el servidor API para la integración y envío de mensajes de WhatsApp del proyecto.

## Inicio Rápido (Desarrollo Local)

Para iniciar la API en tu entorno local con Windows:

1. Instala las dependencias:
```bash
npm install
```

2. Inicia el servidor de desarrollo y el panel visual:
```bash
npm run dev
```

### Accesos:
- **Panel Visual (Dashboard):** [http://localhost:2886](http://localhost:2886)
- **Documentación API (Swagger):** [http://localhost:2785/api/docs](http://localhost:2785/api/docs)
- **API Key predeterminada:** `dev-admin-key`

## Despliegue con Docker

Si prefieres levantarlo con Docker en un entorno de producción:

```bash
docker compose -f docker-compose.dev.yml up -d
```
