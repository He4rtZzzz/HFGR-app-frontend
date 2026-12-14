# HFGR-app Frontend

Frontend compartido de HFGR-app. Esta instantánea separa la interfaz del repositorio integrado; el backend se mantiene en `HFGR-app-backend`.

## Stack

- React 19.3.1 y TypeScript 7.0.2
- Vite 8.4.0 y React Router DOM 7.18.7
- Tailwind CSS 4.3.5 y Animate.css 4.1.1
- Tokens y componentes CSS basados en la guía visual Material 3 del proyecto

## Desarrollo

Requiere Node.js 22.20.0 y npm 10.9.3.

```powershell
npm ci
npm run dev
```

La API local debe estar disponible en `http://127.0.0.1:8000`. La interfaz usa `http://127.0.0.1:8000/api/v1` por defecto; se puede cambiar con `VITE_API_BASE_URL`.

## Validación

```powershell
npm run typecheck
npm test
npm run build
```

Los videos, anotaciones, base de datos y modelos son datos locales y no forman parte de este repositorio. La opción de análisis y guardado registra hallazgos del video defectuoso; en Revisiones se muestra la evidencia con su caja y se permite registrar una decisión humana.
