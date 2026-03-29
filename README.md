# 📚 BIBLIOTHECA — Tu biblioteca personal

App PWA instalable en Android para gestionar tu colección de libros.

## Características
- 🔍 **Buscar por ISBN o título** — conectado a Open Library
- ✏️ **Ingreso manual** — título, autor, género, estado, valoración, notas
- 📸 **Foto de portada** — desde cámara o galería
- 💾 **Guardado local** — datos en tu dispositivo (localStorage)
- 📊 **Estadísticas** — libros leídos, géneros, valoración promedio
- 📱 **Instalable en Android** — funciona como app nativa

---

## 🚀 Publicar en GitHub Pages (gratis)

### Paso 1 — Crear repositorio
1. Ve a [github.com](https://github.com) → **New repository**
2. Nombre: `bibliotheca` (o el que quieras)
3. Marca como **Public**
4. Haz clic en **Create repository**

### Paso 2 — Subir los archivos
Sube los 3 archivos de esta carpeta:
- `index.html`
- `sw.js`
- `manifest.json`
- `README.md`

Puedes hacerlo arrastrando los archivos directamente en GitHub.

### Paso 3 — Activar GitHub Pages
1. Ve a **Settings** de tu repositorio
2. En el menú izquierdo: **Pages**
3. Source: **Deploy from a branch**
4. Branch: `main` → carpeta `/` (root)
5. Haz clic en **Save**

### Paso 4 — Tu app estará en:
```
https://TU_USUARIO.github.io/bibliotheca/
```

---

## 📱 Instalar en tu celular Android

1. Abre la URL en **Chrome** en tu Ulefone Armor 24
2. Chrome mostrará un banner: **"Agregar a pantalla de inicio"**
3. Si no aparece, toca el menú ⋮ → **"Instalar aplicación"**
4. La app aparecerá en tu pantalla de inicio como una app normal

---

## Estructura de archivos
```
bibliotheca/
├── index.html    ← App completa
├── sw.js         ← Service Worker (modo offline)
├── manifest.json ← Configuración PWA
└── README.md     ← Este archivo
```
