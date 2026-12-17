# LaurAna - Tienda de Abarrotes

Web App de gestión para tienda de abarrotes, conectada a Google Sheets mediante Google Apps Script.

## Requisitos

- Node.js 18+ 
- npm

## Instalación

```bash
npm install
```

## Desarrollo

```bash
npm run dev
```

Abre [http://localhost:3000](http://localhost:3000) en tu navegador.

## Producción

```bash
npm run build
npm start
```

## Estructura de Vistas

| Ruta | Rol | Descripción |
|------|-----|-------------|
| `/` | Público | Catálogo de productos |
| `/ventas` | Papá | Dashboard y ventas diarias |
| `/admin` | Luis | Ingreso individual, por factura y lista de productos |
| `/vencimientos` | Todos | Alertas de vencimientos e inventario |
| `/ayuda` | Todos | Manual interactivo |

## Diseño

- **Tipografías:** Fraunces (títulos) + Plus Jakarta Sans (texto), vía `next/font/google`.
- **Estilo:** interfaz clara y cálida, tarjetas con bordes suaves, navegación superior en escritorio y barra inferior en móvil.

| Color | Hex | Uso |
|-------|-----|-----|
| Crema Pastel | `#FAF4F0` | Fondo general |
| Lavanda | `#DCCDEC` | Detalles y bordes |
| Rosa Intenso | `#C2255C` | Botones y acentos |
| Carbón | `#241D1A` | Texto principal |
| Éxito | `#1B7F4F` | Estados positivos |
| Aviso | `#F4B740` | Advertencias |
| Error | `#C93A3A` | Errores y alertas |

## Google Drive - Imágenes

Las imágenes de Google Drive se convierten automáticamente:

- **Link normal:** `https://drive.google.com/file/d/ID/view`
- **Link web:** `https://lh3.googleusercontent.com/u/0/d/ID`

Si una imagen falla, se usa una imagen por defecto.

## Apps Script

URL del endpoint: `https://script.google.com/macros/s/AKfycbzVoOt1ho2uHnGPzzze9kIIkvxjk5oVh47ZKjUEyUfV-Mqe1XWFONpDeBemtOkpHVKfCw/exec`

Endpoints usados (Google Apps Script):
- `GET ?sheet=Productos` — catálogo
- `GET ?sheet=Inventario` — lotes y stock
- `GET ?sheet=Caja_Diaria` — ventas diarias
- `GET ?sheet=Dashboard` — panel de inversión/meta
- `POST { targetSheet, values }` — agrega una fila a la hoja indicada
