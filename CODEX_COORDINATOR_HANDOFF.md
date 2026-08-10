# BES Access Portal · Codex Coordinator Handoff

## Objetivo
Publicar la Biblioteca Documental BES en GitHub Pages bajo la URL oficial:

`https://bl-blos-enterprise-system.github.io/blos-enterprise-system-access-portal/`

## Estado actual
El portal ya está implementado en GitHub en el repositorio operable:

- Repo: `https-bes-access-portal-com/bes-access-portal`
- Branch: `bes-access-portal`
- Frontend: `index.html`
- Ruta interna: `blos-enterprise-system-access-portal/index.html`
- Workflow: `.github/workflows/pages.yml`
- Backend privado: Supabase `fynonimydcyoylruvavy`
- Edge Function documental: `bes-document-library`

## Bloqueo
La GitHub App de ChatGPT/Codex no está instalada en la organización objetivo `bl-blos-enterprise-system`.

Instalación visible actualmente:

- `https-bes-access-portal-com`

Intento de escritura en `bl-blos-enterprise-system/blos-enterprise-system-access-portal`:

- Resultado: `403 Resource not accessible by integration`

## Acción requerida por Owner de GitHub
Instalar o modificar la instalación de la GitHub App para incluir:

1. `bl-blos-enterprise-system/blos-enterprise-system-access-portal`
2. `bl-blos-enterprise-system/bl-blos-enterprise-system.github.io`

Permisos mínimos:

- Contents: Read and write

Permisos recomendados:

- Workflows: Read and write
- Pages: Read and write, si GitHub lo solicita

## Acción inmediata después de autorización
1. Copiar `index.html` del repo operable al repo objetivo.
2. Copiar/crear `.nojekyll`.
3. Crear/actualizar `.github/workflows/pages.yml` si el repo usa GitHub Actions para Pages.
4. Confirmar que la ruta `/blos-enterprise-system-access-portal/` existe.
5. Validar carga pública en GitHub Pages.

## Criterio de éxito
La URL oficial debe abrir el portal BES en GitHub Pages:

`https://bl-blos-enterprise-system.github.io/blos-enterprise-system-access-portal/`

El portal debe mostrar:

- Login BES.
- Biblioteca por pilar/módulo.
- Acciones Ver / Imprimir / Descargar.
- Editables restringidos por rol.
- Supabase como backend privado, no como portal público.
