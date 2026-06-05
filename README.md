# Masterclass Soft Glam — Deploy híbrido (Vercel + Shopify checkout)

Landing page premium servida desde Vercel + checkout/pasarela de pagos manejado por Shopify. Lo mejor de los dos mundos: velocidad y responsive de Vercel + cart/checkout/Mercado Pago/Wompi/ePayco nativos de Shopify.

## Estructura

```
vercel-landing/
├── index.html      ← landing completa (HTML + CSS + JS inline)
├── vercel.json     ← config de headers y cache
├── assets/         ← 8 archivos: 3 videos + 5 fotos
└── README.md       ← este archivo
```

## Antes de hacer deploy — 2 cosas en Shopify (5 minutos)

### 1. Crea el producto "Masterclass Soft Glam"

1. Admin Shopify → **Productos → Agregar producto**.
2. Datos:
   - **Título:** `Masterclass Soft Glam`
   - **Descripción:** la que quieras (no se ve desde Vercel, solo en el checkout)
   - **Precio:** `60.000` COP
   - **Envío:** ❌ desactivar "Este es un producto físico"
   - **Inventario:** ✅ activar "Seguir vendiendo cuando se agote el inventario" si no quieres límite
3. **URL del producto (handle):** abajo a la derecha en "Search engine listing", ponlo como `masterclass-soft-glam`.
4. **Guardar**.

Después de guardar, tu producto queda en:
```
https://1qwwq8-k3.myshopify.com/products/masterclass-soft-glam
```

### 2. Activa Mercado Pago (u otra pasarela)

1. Admin Shopify → **Configuración → Pagos**.
2. En "Pasarelas de pago de terceros" busca **Mercado Pago Checkout Pro** o la que prefieras (Wompi, ePayco, PayU también funcionan en Colombia).
3. Click **Activar** → ingresa tu Access Token / API keys del proveedor.
4. **Guardar**.

Listo. Cuando un cliente pulse "Reservar mi cupo" en tu landing de Vercel, será redirigido a la página del producto de Shopify, hará click en "Comprar", y entrará al checkout con tu pasarela ya configurada.

## Configurar la URL del checkout en la landing

Abre `index.html` en cualquier editor de texto (incluso Notepad). Busca esta línea cerca del inicio del bloque `<script type="text/babel">`:

```js
const CHECKOUT_URL = 'https://1qwwq8-k3.myshopify.com/products/masterclass-soft-glam';
```

Tienes 2 opciones según el flujo de compra que prefieras:

**A. Llevar al producto** (recomendado para confianza)
```js
const CHECKOUT_URL = 'https://1qwwq8-k3.myshopify.com/products/masterclass-soft-glam';
```
El cliente ve la página del producto, pulsa "Comprar ahora", llena su info, paga.

**B. Llevar directo al checkout** (más rápido, mejor conversión)
```js
const CHECKOUT_URL = 'https://1qwwq8-k3.myshopify.com/cart/add?id=VARIANT_ID&return_to=/checkout';
```
Reemplaza `VARIANT_ID` por el ID del variant de tu producto. Para obtenerlo: en el Admin de Shopify abre el producto, la URL del navegador termina en `/products/12345?variant=67890` — el `67890` es tu variant ID.

El cliente pulsa el botón → agrega al carrito y va directo al checkout. Un click menos = más conversión.

## Deploy a Vercel — 3 caminos (de más fácil a más técnico)

### 🟢 Camino 1: Vercel drag-and-drop desde el navegador (lo más simple)

1. Ve a **[vercel.com](https://vercel.com)** y crea cuenta gratis (sign up con tu Google o GitHub).
2. Click **"Add New..." → "Project"**.
3. En la siguiente pantalla, busca abajo el link **"deploy from local files"** o equivalente. Vercel te permite arrastrar la carpeta.
4. **Arrastra la carpeta `vercel-landing`** completa.
5. Project Name: `softglam-alejandra-galeano` (o el que quieras).
6. Framework Preset: **"Other"** (no es Next.js, es HTML estático).
7. Click **Deploy**.
8. En 30 segundos te da una URL del estilo `softglam-alejandra-galeano.vercel.app`.

### 🟡 Camino 2: Netlify drop (alternativa aún más fácil)

Si Vercel te complica, **Netlify** tiene un drop ridículamente simple:

1. Ve a **[app.netlify.com/drop](https://app.netlify.com/drop)**.
2. **Arrastra la carpeta `vercel-landing`** completa al área grande.
3. En 30 segundos te da una URL del estilo `serene-mochi-abc123.netlify.app`.
4. Click "Site overview" → "Change site name" para ponerle un nombre bonito.

Netlify es virtualmente idéntico a Vercel para sitios estáticos — misma velocidad, mismo CDN global. Si Vercel te da fricción, Netlify es plan B garantizado.

### 🔵 Camino 3: Vercel CLI (si te manejas con terminal)

```bash
npm i -g vercel
cd vercel-landing
vercel
```

Sigue las prompts (login con email, project name, defaults para todo lo demás). Deploy en 20 segundos.

## Conectar tu dominio propio (opcional)

Si tienes un dominio (ej. `alejandragaleano.com`), después del deploy:

1. **En Vercel:** Project → Settings → Domains → Add → escribe `tudominio.com`.
2. **En tu proveedor de dominio** (GoDaddy, Namecheap, etc): cambia los DNS según las instrucciones que te muestra Vercel (normalmente un CNAME apuntando a `cname.vercel-dns.com`).
3. En 5-30 minutos propaga.

## Editar texto, fechas y precios después del deploy

Todo el copy de la landing está dentro de `index.html`. Lo que más vas a querer cambiar:

| Qué | Buscar en el archivo |
|---|---|
| Fecha de la clase (hero) | `sábado 21 de junio` |
| Fecha del countdown | `new Date('2026-06-21T16:00:00-05:00')` |
| Precio | `$60.000 COP` |
| URL del checkout | `const CHECKOUT_URL` |
| Bio de Alejandra | `[X] años de experiencia` |
| Reseñas | array `REVIEWS` |
| FAQ | array `FAQS` |

Después de editar:
- Si usaste drag-and-drop: vuelve a Vercel/Netlify y arrastra de nuevo la carpeta (sobreescribe la versión anterior).
- Si usaste CLI: corre `vercel --prod` otra vez en la carpeta.

## Notas de rendimiento

- La página depende de Tailwind CDN + React UMD + Babel standalone. Para una landing de campaña va perfecto (~500ms al primer paint en buena conexión).
- Para optimización futura: precompilar Tailwind a CSS estático y precompilar JSX a JS plano. Reduce ~300KB. No es necesario para lanzar hoy.
- Los videos pesan 1-2 MB cada uno (total ~5 MB en assets). Se cargan lazy. En conexión 4G se ven fluidos.

## Si algo falla después del deploy

1. **La landing carga pero los videos no se reproducen:** revisa la consola del navegador (F12). Si dice errores de CORS, es porque algún navegador raro bloquea autoplay. La landing ya tiene un fallback que reproduce los videos al primer toque/click del usuario.

2. **El botón "Reservar mi cupo" no lleva al checkout:** verifica que la variable `CHECKOUT_URL` en `index.html` apunte al producto correcto y que el producto exista en Shopify.

3. **El producto de Shopify dice "Producto no disponible":** verifica que esté publicado en "Tienda online" (panel derecho del producto en Admin Shopify).

4. **El checkout no acepta tarjetas:** revisa que tengas activado un método de pago en Configuración → Pagos.
