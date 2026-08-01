# BES-PKG-001 · Arquitectura Maestra Senior BES

Paquete privado de documentación BES cargado el 2026-07-31.

## Gobierno de acceso

- Portal público: GitHub Pages.
- Documentos y activos: Supabase con JWT + RLS.
- Editables: `owner_only`.
- Owner: `a.martinez@bestlinen.mx`.
- Lectura ejecutiva: roles asignados `owner`, `admin`, `architect`, `manager`.

## Activos registrados en Supabase

| Asset | Archivo | Visibilidad |
|---|---|---|
| `source_editable` | `BES-MAN-ARQ-001-v1.0_Arquitectura_Maestra_Senior_BES.doc` | Owner only |
| `dashboard_xlsx` | `BES-DASH-001-v1.0_Dashboard_Matriz_Maestra_BES.xls` | Owner only |
| `presentation_pptx` | `BES-PPT-001-v1.0_Presentacion_Ejecutiva_BES.ppt` | Owner only |
| `portal_html` | `bes-biblioteca-paquete-001.html` | Owner only |
| `published_pdf` | `BES-MAN-ARQ-001-v1.0_Lectura_Ejecutiva_BES.html` | Roles asignados |

## Endpoint privado

`https://fynonimydcyoylruvavy.supabase.co/functions/v1/bes-document-download?code=BES-MAN-ARQ-001&asset=published_pdf`

Requiere sesión Supabase/JWT activa. La autorización final la resuelve RLS en `public.document_assets`.

## Release

`BESPORTAL v1.9.1-content-001`

"}