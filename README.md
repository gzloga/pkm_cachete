# Pokémon Cachete

![Pokémon Edición Cachete](img/portada.jpg)

Minijuego web autocontenido estilo Pokémon Rojo Fuego (GBA), optimizado para móvil y PC.

## Qué hay que subir a GitHub Pages

Sube todo el contenido de esta carpeta manteniendo exactamente la estructura y los nombres de archivo (incluidos espacios y la `ñ`):

- `index.html`
- `.nojekyll`
- `.gitignore`
- `README.md`
- `img/` (con los 12 sprites `.png` y `portada.jpg` — 13 imágenes en total)

## Cómo publicarlo en GitHub Pages

### Opción A — Desde la web de GitHub (sin instalar Git)

1. Crea un repositorio nuevo y público en GitHub (por ejemplo, `pokemon-cachete`).
2. Pulsa **Add file → Upload files**.
3. Arrastra `index.html`, `.nojekyll`, `.gitignore`, `README.md` y la carpeta **`img`** completa.
   - Si tu navegador no conserva los archivos que empiezan por punto (`.nojekyll`, `.gitignore`) al arrastrar, puedes crear `.nojekyll` después con **Add file → Create new file**, escribir `.nojekyll` como nombre y confirmar el commit.
4. Pulsa **Commit changes**.
5. Ve a **Settings → Pages**.
6. En **Build and deployment → Source**, elige **Deploy from a branch**.
7. Selecciona la rama `main` y la carpeta `/ (root)`, y pulsa **Save**.
8. Espera 1–2 minutos y abre tu enlace: `https://<tu-usuario>.github.io/pokemon-cachete/`.

### Opción B — Con Git desde la terminal

```bash
git init -b main
git add .
git commit -m "Publicar Pokémon Cachete"
git remote add origin https://github.com/<tu-usuario>/pokemon-cachete.git
git push -u origin main
```

Después, activa **Settings → Pages → Branch: `main` / `(root)` → Save**.
