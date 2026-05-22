# INSTRUCCIONES — Subir FARO a GitHub Pages
# Tiempo estimado: 15 minutos

## PASO 1 — Crear el repositorio en GitHub

1. Ir a https://github.com/new
2. Configurar:
   - Repository name: faro
   - Description: Tu guía hacia la libertad financiera · Financial Decision OS para la comunidad hispana
   - Visibility: Public  ← IMPORTANTE (GitHub Pages gratis requiere público)
   - NO marcar "Add README" (ya lo tenemos)
3. Click "Create repository"

---

## PASO 2 — Subir los archivos (opción sin terminal)

### Opción A: Drag & Drop (más fácil)
1. En tu repositorio nuevo, click en "uploading an existing file"
2. Arrastra TODOS estos archivos:
   - index.html
   - README.md
   - LICENSE
   - .gitignore
3. También sube la carpeta .github/workflows/pages.yml
   (primero crea la carpeta .github/workflows en GitHub, luego sube pages.yml)
4. Commit message: "feat: initial FARO v2.0.1 deploy"
5. Click "Commit changes"

### Opción B: Terminal (si tienes Git instalado)
```bash
cd /ruta/a/tu/carpeta/faro-github

git init
git add .
git commit -m "feat: initial FARO v2.0.1 deploy"
git branch -M main
git remote add origin https://github.com/hiriam/faro.git
git push -u origin main
```

---

## PASO 3 — Activar GitHub Pages

1. En tu repositorio, ir a Settings (⚙️)
2. En el menú izquierdo: "Pages"
3. En "Source": seleccionar "GitHub Actions"
4. El workflow se ejecuta automáticamente

⏳ Esperar ~2 minutos

5. Tu app estará en: https://hiriam.github.io/faro

---

## PASO 4 — Verificar

Abrir https://hiriam.github.io/faro
Si carga correctamente: ✅ deploy exitoso

---

## PARA ACTUALIZACIONES FUTURAS

### Subir nueva versión:
1. En GitHub, navegar a index.html
2. Click en el ícono de lápiz (Edit)
3. Borrar todo el contenido
4. Pegar el nuevo index.html
5. Commit: "feat: update to v2.x.x"
6. GitHub Actions re-despliega automáticamente en ~2 minutos

### O con terminal:
```bash
cp /nueva/version/index.html ./index.html
git add index.html
git commit -m "feat: update FARO v2.x.x"
git push
```

---

## POSIBLES PROBLEMAS

### "Page not found" después del deploy
→ Verificar que el archivo se llama exactamente `index.html` (minúsculas)
→ Ir a Actions tab y verificar que el workflow corrió sin errores

### El workflow falla
→ Ir a Settings → Pages → cambiar Source a "Deploy from a branch" → main / root
→ Esto es el método alternativo sin GitHub Actions

### La app carga pero algo no funciona
→ Abrir DevTools (F12) → Console → reportar el error
