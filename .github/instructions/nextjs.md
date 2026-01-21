# Copilot Context: NextJS

Usar cuando el proyecto sea NextJS.

## Base
- App Router por defecto.
- Server Components primero.
- Client Components solo cuando se necesita estado, eventos o browser APIs.
- TypeScript y tipado estricto si aplica.

## Rendering y routing
- Usar layouts para UI compartida.
- Usar route groups para separar secciones sin afectar URL.
- Definir si rutas son estaticas o dinamicas.

## Data y rendimiento
- Data fetching en server.
- Evitar librerias pesadas en client.
- Definir cache y revalidacion cuando aplique.

## Errores y estados
- Definir `loading.tsx` y `error.tsx` en rutas criticas.
- Manejar errores con mensajes claros.
- Evitar exponer detalles internos al cliente.

## Seguridad y DX
- Validar inputs en server.
- Evitar exponer secretos en client.
- Cambios pequenos y faciles de revisar.
