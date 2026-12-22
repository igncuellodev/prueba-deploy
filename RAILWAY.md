# Despliegue en Railway

El proyecto usa dos servicios del mismo repositorio. Sube estos cambios a GitHub antes de conectarlo a Railway.

1. Crea un proyecto en Railway y agrega un servicio desde el repositorio. En Settings → Source, configura Root Directory como `/backend`. Railway detectará su Dockerfile.
2. En Settings → Networking del backend, genera un dominio público. Comprueba que `https://DOMINIO_BACKEND/` responda.
3. Agrega un segundo servicio desde el mismo repositorio y configura Root Directory como `/frontend`.
4. En Variables del frontend, define `VITE_API_URL=https://DOMINIO_BACKEND`, sin barra final, usando el dominio público real del paso 2. Esta variable se usa al construir la aplicación; si cambia, hay que volver a desplegar el frontend.
5. Despliega el frontend y genera su dominio público en Networking. Abre ese dominio para usar la aplicación.

Mantén una sola réplica del backend: las salas viven en memoria y no se comparten entre procesos. Se pierden al reiniciar o desplegar el backend. Para conservarlas o escalar se necesita almacenamiento compartido y cambios adicionales.

En desarrollo local, si no se define `VITE_API_URL`, el frontend continúa usando `http://localhost:5000`. El backend puede iniciarse desde `backend` con su entorno virtual y `python app.py`.
