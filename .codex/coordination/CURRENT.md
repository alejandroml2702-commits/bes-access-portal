# Codex Coordinator · BES Access Portal

Estado: **bloqueado por autorización externa de GitHub App**

## Objetivo activo
Publicar y mantener la Biblioteca Documental BES en GitHub Pages, con Supabase únicamente como backend privado de autenticación, roles y documentos.

## Repo operable actualmente
- `https-bes-access-portal-com/bes-access-portal`
- Branch: `bes-access-portal`
- Portal: `index.html`
- Ruta interna: `blos-enterprise-system-access-portal/index.html`
- Workflow Pages: `.github/workflows/pages.yml`

## Repo objetivo del portal público
- `bl-blos-enterprise-system/blos-enterprise-system-access-portal`
- URL objetivo: `https://bl-blos-enterprise-system.github.io/blos-enterprise-system-access-portal/`

## Bloqueo real
La GitHub App activa no está instalada en `bl-blos-enterprise-system`; la única instalación visible está en `https-bes-access-portal-com`.

Intento de escritura en repo objetivo:
- Acción: crear `.codex/coordination/project.yaml`
- Resultado: `403 Resource not accessible by integration`

## Acción requerida para liberar trabajo
Instalar/autorizar la GitHub App en la organización `bl-blos-enterprise-system` y seleccionar estos repositorios:

1. `bl-blos-enterprise-system/blos-enterprise-system-access-portal`
2. `bl-blos-enterprise-system/bl-blos-enterprise-system.github.io`

Permiso mínimo requerido:
- Contents: Read and write

Recomendado:
- Workflows: Read and write
- Pages: Read and write, si GitHub lo solicita

## Siguiente ejecución cuando se libere
1. Confirmar que `bl-blos-enterprise-system` aparece en `list_installations`.
2. Probar escritura con `.codex/coordination/project.yaml`.
3. Publicar `index.html` final en el repo objetivo.
4. Confirmar `.nojekyll`.
5. Confirmar/crear workflow GitHub Pages.
6. Verificar URL pública final.
