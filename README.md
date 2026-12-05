# Chez Barbotine (React + Vite)

Web de la asociación de cerámica Chez Barbotine (Pessac): portada animada (GSAP + Lenis),
cursos cargados desde `public/data/cours.json`, y espacio de miembros opcional (Firebase).

## Desarrollo local
```bash
npm install
cp .env.example .env.local   # opcional: solo si usas login
npm run dev
```

## Dónde se edita cada cosa
- **Cursos y precios:** `public/data/cours.json`
- **Correo, Instagram y enlace de HelloAsso:** `src/config.js` (mientras `helloassoUrl` esté vacío, "Adhérer" abre un correo)
- **Textos de la portada:** `src/components/Hero.jsx` y `src/components/Journey.jsx`
- **Colores:** variables al inicio de `src/index.css`

## Build
```bash
npm run build
npm run preview
```

## Subir a GitHub
```bash
git init
git add .
git commit -m "Version React/Vite de Chez Barbotine"
git branch -M main
git remote add origin https://github.com/<usuario>/<repositorio>.git
git push -u origin main
```

## Desplegar en Vercel
1. En vercel.com: **Add New > Project** e importar el repositorio.
2. Vercel detecta Vite (build `npm run build`, salida `dist`).
3. Si usas login, añadir en **Settings > Environment Variables** las variables de `.env.example`.
4. Cada `git push` a `main` despliega automáticamente.

## Rutas
`/` · `/cours` · `/galerie` · `/evenements` · `/connexion` · `/inscription` · `/profil` · `/admin`
