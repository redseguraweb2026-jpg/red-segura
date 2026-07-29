# Red Segura — GitHub Pages

Sitio web estático de una sola página, preparado para publicarse directamente con GitHub Pages.

## Publicación rápida

1. Crea un repositorio nuevo en GitHub, por ejemplo `red-segura`.
2. Sube **el contenido de esta carpeta** a la raíz del repositorio:
   - `index.html`
   - `.nojekyll`
   - `assets/`
   - `README.md`
3. Abre `Settings` → `Pages`.
4. En `Build and deployment`, selecciona:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main`
   - **Folder:** `/(root)`
5. Presiona `Save`.

La dirección normalmente quedará así:

`https://TU-USUARIO.github.io/red-segura/`

## Publicar mediante Git

```bash
git init
git add .
git commit -m "Publicar sitio Red Segura"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/red-segura.git
git push -u origin main
```

Después activa GitHub Pages siguiendo los pasos anteriores.

## Estructura

- `index.html`: página completa con estilos y JavaScript integrados.
- `.nojekyll`: evita procesamiento innecesario de Jekyll.
- `assets/`: logotipos y documentos PDF descargables.
