# Frontend — TechStore Manager

Directorio con la aplicación frontend (React) del proyecto TechStore Manager.

Requisitos

- Node.js (v16+ recomendado)
- npm (v8+ recomendado)

Instalación

1. Abrir una terminal en esta carpeta `frontend-techstore`.
2. Instalar dependencias:

```bash
npm install
```

Ejecución en desarrollo

1. Asegúrate de que el backend esté corriendo (ver `../backend-techstore`).
2. Ejecuta:

```bash
npm start
```

La aplicación se abrirá en `http://localhost:3000`.

Pruebas

```bash
npm test -- --watchAll=false
```

Build de producción

```bash
npm run build
```

Notas

- La aplicación usa `REACT_APP_API_URL` para formar las llamadas a la API. Si no está definida, usará la ruta relativa `/productos`.
