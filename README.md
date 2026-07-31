# BLOS Enterprise System · Biblioteca documental BES

Portal documental publicado desde GitHub y conectado a Supabase como backend privado.

## Estado

- `index.html` publicado en GitHub.
- `.nojekyll` activo para GitHub Pages.
- Backend documental: `bes-document-library` en Supabase.
- Acciones disponibles en la misma celda del documento: Ver / Imprimir / Descargar.

## Reglas de acceso

| Tipo de documento | Permiso |
|---|---|
| Lectura / HTML / PDF / vista controlada | Usuarios BES autenticados |
| Ver / imprimir | Usuarios BES autenticados |
| Descargar no editable | Usuarios BES autenticados |
| Word / Excel / PowerPoint / ZIP editable | Dirección, Gerencia, Administrador y Owner |
| Crear / modificar / versionar | Owner |

## Backend

El frontend está en GitHub. Supabase se usa únicamente para autenticación, RLS, roles y entrega privada de activos documentales.
