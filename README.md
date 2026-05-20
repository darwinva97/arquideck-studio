# Arquideck Studio

Landing estática de un estudio de arquitectura y remodelación premium con planes de pago a crédito. Construida con [Astro](https://astro.build/) y desplegada en Cloudflare Pages.

## Stack

- **Astro 5** — sitio 100% estático, sin JS de cliente.
- **CSS puro** — sin frameworks. Paleta oscura con acentos dorados, tipografías Cormorant Garamond + Inter.
- **Botón flotante de WhatsApp** con animación de pulso.

## Características

- Hero con grid arquitectónica.
- Servicios (diseño, remodelación, ampliaciones, interiorismo).
- Galería de proyectos.
- 3 planes de pago a crédito (3, 12, 24 meses).
- Sección de proceso paso a paso.
- CTA con botón a WhatsApp.
- Responsive y accesible.

## Desarrollo

```bash
npm install
npm run dev      # http://localhost:4321
npm run build    # output en ./dist
npm run preview
```

## Despliegue

El sitio se sirve desde `./dist` y se publica en Cloudflare Pages.

```bash
npx wrangler pages deploy dist --project-name=arquideck-studio
```

## Personalización rápida

- **Número de WhatsApp**: editar `src/components/WhatsAppButton.astro` (variable `phone`) y los links en `src/pages/index.astro`.
- **Textos y servicios**: editar `src/pages/index.astro`.
- **Colores**: variables CSS en `src/layouts/Layout.astro`.

---

Hecho con Astro · Diseñado con precisión, construido con propósito.
