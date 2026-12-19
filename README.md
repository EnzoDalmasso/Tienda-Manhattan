# Tienda Manhattan

![Next.js](https://img.shields.io/badge/Next.js-15-black?logo=nextdotjs)
![React](https://img.shields.io/badge/React-19-149eca?logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178c6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-38bdf8?logo=tailwindcss&logoColor=white)

**English** · [Español](#español)

## English

Online store for **Manhattan**, a women's clothing shop in Cañada de Gómez (Santa Fe, Argentina) with two branches that currently sells through Instagram and WhatsApp.

The goal is to show how its own store would work: catalog with filters, stock per branch, cart and a checkout with store pickup or home delivery. It is a working demo; products and prices are sample data.

**Main features**
- Catalog filters by category, price, size, color and brand, with debounced search and sorting; the state lives in the URL.
- Product page with zoom gallery, color and size selection, size guide and availability in each branch.
- Cart with free-shipping progress bar and a three-step checkout (customer details, delivery, payment method).
- Branches page and favorites list.

**Tech stack:** Next.js 15 (App Router), React 19, TypeScript (strict), Tailwind CSS 4, Radix UI, Zustand, Framer Motion.

> The complete documentation (setup, architecture and details) is in Spanish below.

---

## Español

Tienda online para **Manhattan**, un local de ropa de mujer de Cañada de Gómez (Santa Fe) con dos sucursales que hoy vende por Instagram y WhatsApp.

El objetivo es mostrar cómo funcionaría su tienda propia: catálogo con filtros, stock por sucursal, carrito y un checkout que contempla retiro en local o envío. Es una demo funcional; los productos, precios, direcciones y fotos son datos de prueba y el pago es simulado.

## Contenido

- [Funcionalidades](#funcionalidades)
- [Stack](#stack)
- [Arquitectura](#arquitectura)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Instalación y ejecución](#instalación-y-ejecución)
- [Seguridad](#seguridad)
- [Datos de prueba](#datos-de-prueba)
- [Próximos pasos](#próximos-pasos)
- [Autor](#autor)

## Funcionalidades

| Sección | Qué hace |
|---|---|
| **Inicio** | Hero, marcas, categorías, pestañas de destacados / más vendidos / en oferta, carrusel de nuevos ingresos, banner de promo con cuenta regresiva, opiniones, sucursales y grilla de Instagram. |
| **Catálogo** (`/catalogo`) | Filtros por categoría, precio, talle, color y marca, búsqueda con debounce y cinco criterios de orden. El estado vive en la URL, así que una búsqueda filtrada se puede compartir como link. |
| **Producto** (`/producto/[slug]`) | Galería con zoom al pasar el mouse y vista ampliada, selección de color y talle con validación, guía de talles, disponibilidad en cada sucursal y consulta por WhatsApp con el producto ya escrito en el mensaje. |
| **Carrito** (`/carrito` y panel lateral) | Cantidades editables, barra de progreso hacia el envío gratis y resumen con cuotas. |
| **Checkout** (`/checkout`) | Tres pasos: datos del cliente, entrega (retiro en sucursal o envío a domicilio) y medio de pago. Calcula envío, descuento por transferencia y genera un número de pedido. |
| **Sucursales** (`/sucursales`) | Dirección, horarios, teléfono, mapa de Google Maps y acceso directo a WhatsApp de cada local. |
| **Favoritos** (`/favoritos`) | Lista de productos guardados con el corazón de cada tarjeta. |

Reglas de negocio implementadas en el checkout (`src/lib/services/orders.ts`):

- Envío gratis desde $150.000; por debajo cuesta $8.900. El retiro en sucursal no tiene costo.
- Pagando por transferencia se aplica un 10% de descuento sobre el subtotal.
- El pago en efectivo solo se habilita con retiro en local.

El carrito, los favoritos y la sucursal elegida se guardan en `localStorage`, así que sobreviven a un refresh.

## Stack

| Capa | Tecnología |
|---|---|
| Framework | Next.js 15 (App Router), React 19 |
| Lenguaje | TypeScript en modo estricto |
| Estilos | Tailwind CSS 4, con tokens de color definidos en `globals.css` |
| Componentes base | Estilo shadcn/ui sobre Radix UI (Dialog, Accordion, Slot) y class-variance-authority |
| Estado del cliente | Zustand con el middleware `persist` |
| Animaciones | Framer Motion |
| Íconos y avisos | Lucide React, Sonner |
| Tipografías | Cormorant Garamond y Jost, cargadas con `next/font` |
| Imágenes | `next/image` con salida AVIF/WebP |

No hay backend ni base de datos: los datos son módulos TypeScript y todas las páginas se generan estáticas en el build (36 en total, incluidas las 24 fichas de producto vía `generateStaticParams`).

## Arquitectura

Las páginas principales (inicio, catálogo, producto y sitemap) piden la información a una capa de servicios con funciones `async`, que hoy leen de archivos locales. Para conectar una base de datos alcanza con cambiar el cuerpo de esas funciones, sin tocar las páginas.

Quedan algunos componentes cliente (búsqueda, favoritos, sugerencias del carrito, contadores de categorías) que todavía importan los datos de prueba directamente; pasarlos por la capa de servicios es parte de los próximos pasos.

```mermaid
flowchart LR
    subgraph Servidor["Build / Server Components"]
        P["Páginas<br/>src/app"] --> S["Servicios<br/>src/lib/services"]
        S --> D["Datos de prueba<br/>src/lib/data"]
    end
    subgraph Cliente["Navegador"]
        C["Componentes cliente<br/>carrito, filtros, checkout"] --> Z["Stores Zustand<br/>src/store"]
        Z --> L[("localStorage")]
    end
    P -- props --> C
```

Algunas decisiones concretas:

- **Server y client components separados.** Las páginas son server components que obtienen los datos y se los pasan a componentes cliente solo donde hace falta interactividad (filtros, galería, checkout).
- **Filtros en la URL.** El catálogo lee y escribe `searchParams` (`categoria`, `talle`, `color`, `marca`, `precio`, `oferta`, `sort`, `q`) en lugar de guardar los filtros en estado local. El filtrado y el orden están en una función pura, `filterProducts`, reutilizable desde servidor o cliente.
- **Hidratación segura.** El estado persistido se lee recién después del montaje (`useHydrated`) para evitar diferencias entre el HTML del servidor y el del cliente.
- **Modelos pensados para una base relacional.** `Product`, `Branch`, `CartItem` y el stock por sucursal (`Record<branchId, unidades>`) están definidos en `src/lib/types.ts` con la forma que tendrían las tablas.

## Estructura del proyecto

```
src/
├── app/                  Rutas (App Router), layout raíz, sitemap y robots
│   ├── catalogo/
│   ├── producto/[slug]/
│   ├── carrito/
│   ├── checkout/
│   ├── sucursales/
│   └── favoritos/
├── components/
│   ├── ui/               Primitivas: Button, Badge, Input, Sheet, Dialog, Accordion
│   ├── layout/           Header, footer, menú móvil, búsqueda, panel del carrito, botón de WhatsApp
│   ├── home/             Secciones de la página de inicio
│   ├── catalog/          Grilla con filtros y orden
│   ├── product/          Tarjeta, galería, información de producto, guía de talles
│   ├── checkout/         Página de carrito y checkout por pasos
│   └── shared/           Logo, precio, favoritos, animaciones de entrada, íconos
├── hooks/                useHydrated
├── lib/
│   ├── types.ts          Modelos de dominio
│   ├── utils.ts          Formato de precios ARS, links de WhatsApp, helpers
│   ├── data/             Productos, categorías, marcas, sucursales e imágenes
│   └── services/         catalog.ts (consultas y filtros) y orders.ts (totales y pedido)
└── store/                cart, wishlist y branch (Zustand)
```

## Instalación y ejecución

**Requisitos:** Node.js 18.18 o superior (recomendado 20+) y npm.

```bash
git clone https://github.com/EnzoDalmasso/Tienda-Manhattan.git
cd Tienda-Manhattan
npm install
npm run dev
```

La app queda en http://localhost:3000.

| Comando | Uso |
|---|---|
| `npm run dev` | Servidor de desarrollo |
| `npm run build` | Build de producción |
| `npm run start` | Sirve el build de producción |
| `npm run typecheck` | Chequeo de tipos con `tsc` |

### Variables de entorno

No hace falta ninguna para correr el proyecto. Hay una opcional, documentada en `.env.example`:

| Variable | Descripción | Valor por defecto |
|---|---|---|
| `NEXT_PUBLIC_SITE_URL` | Dominio público. Se usa en el sitemap, `robots.txt`, la URL canónica y Open Graph. Acepta el valor con o sin `https://`. | `http://localhost:3000` |

Para definirla localmente, copiá `.env.example` como `.env.local`.

## Seguridad

- **Sin credenciales en el repo.** El `.gitignore` excluye cualquier archivo `.env` (salvo `.env.example`, que no tiene valores) y archivos de claves como `.pem`, `.key` y `.pfx`.
- **Cabeceras HTTP** configuradas en `next.config.ts` para todas las rutas: `Content-Security-Policy`, `Strict-Transport-Security`, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy` y `Permissions-Policy`. Además se desactiva la cabecera `X-Powered-By` y los source maps del navegador.
- **CSP solo en producción**, porque el modo desarrollo de Next.js necesita `unsafe-eval` para el hot reload. La política limita las imágenes al propio sitio y a Unsplash, y los iframes a Google Maps.
- **Ningún dato sale del navegador.** El checkout y el newsletter no tienen backend: no envían información a ningún servidor.

Cuando se agreguen integraciones, las claves privadas (por ejemplo el access token de Mercado Pago o la service role de Supabase) deben quedar como variables de entorno leídas solo del lado del servidor, nunca con el prefijo `NEXT_PUBLIC_`.

## Datos de prueba

Todo lo que se ve en la tienda sale de `src/lib/data/` y es de muestra:

| Archivo | Contenido |
|---|---|
| `products.ts` | 24 productos con precios, talles, colores y stock por sucursal |
| `store.ts` | Configuración de la tienda, 7 categorías, 5 marcas, 2 sucursales, opiniones y guía de talles |
| `images.ts` | Fotos de Unsplash usadas como placeholder |

Las direcciones y horarios de las sucursales son inventados y hay que reemplazarlos por los reales antes de publicar el sitio.

## Próximos pasos

- Llevar productos, stock por sucursal y pedidos a una base de datos (Supabase/PostgreSQL), reemplazando las funciones de `src/lib/services/`.
- Hacer que los componentes cliente que hoy leen `src/lib/data/` directamente consuman los datos vía servicios o props.
- Cobro real con Mercado Pago desde un Server Action que valide precio y stock en el servidor antes de crear la preferencia de pago.
- Panel de administración para cargar productos y actualizar stock sin tocar código.
- Tests de las reglas de negocio de `orders.ts` y de `filterProducts`.

## Autor

**Enzo Dalmasso**

- GitHub: [@EnzoDalmasso](https://github.com/EnzoDalmasso)
- Portfolio: [porfolio-enzo-dalmasso.vercel.app](https://porfolio-enzo-dalmasso.vercel.app/)
