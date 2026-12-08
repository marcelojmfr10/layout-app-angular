# 04-layout-app

App de layout administrativo que consume la librería publicada `jmfr-side-menu`.

## Stack

- Angular 20.2.0
- TypeScript 5.9.3
- Tailwind CSS 4.1.13
- RxJS 7.8.0

## Arquitectura

- Layout con rutas hijas lazy; el menú lateral proviene del paquete npm (ver `05-jmfr-workspace`).

### Estructura

| Ruta | Contenido |
|---|---|
| `src/app/modules/admin/` | Layout y páginas summary/projects |
| `src/app/modules/shared/` | side-menu |

## Puesta en marcha

```bash
pnpm install
pnpm start
```

## Scripts

| Comando | Ejecuta |
|---|---|
| `pnpm start` | `ng serve` |
| `pnpm run build` | `ng build` |
| `pnpm run watch` | `ng build --watch --configuration development` |
| `pnpm test` | `ng test` |
