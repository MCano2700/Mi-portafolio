# 🗂️ Portafolio Personal — Alex Moreno

Sitio web de portafolio profesional desarrollado con **Bootstrap 5**, HTML5, CSS3 y JavaScript vanilla.

## ✨ Características

- Diseño oscuro elegante con acentos dorados (con modo claro)
- Totalmente responsive (mobile, tablet, desktop)
- Animaciones suaves con AOS (Animate On Scroll)
- Navbar sticky con efecto blur al hacer scroll
- Filtro interactivo de proyectos
- Barras de habilidades animadas
- Formulario de contacto con estado de éxito
- Modo oscuro / claro persistente (localStorage)
- Botón "volver arriba"
- Tipografía: Playfair Display + DM Sans + DM Mono

## 📁 Estructura de archivos

```
portfolio/
├── index.html      # Estructura principal
├── style.css       # Estilos personalizados
├── script.js       # Lógica interactiva
└── README.md       # Este archivo
```

## 🚀 Publicar en GitHub Pages

### Paso 1 — Inicializar repositorio Git local

```bash
cd portfolio
git init
git add .
git commit -m "feat: portafolio profesional inicial"
```

### Paso 2 — Crear repositorio en GitHub

1. Ve a [github.com](https://github.com) e inicia sesión.
2. Haz clic en **New repository** (botón verde).
3. Nombre sugerido: `portafolio` o `tu-usuario.github.io`
4. Deja el repositorio en **Public**.
5. **NO** marques "Initialize this repository with a README".
6. Haz clic en **Create repository**.

### Paso 3 — Conectar y subir el código

Copia los comandos que muestra GitHub, similar a:

```bash
git remote add origin https://github.com/TU-USUARIO/portafolio.git
git branch -M main
git push -u origin main
```

### Paso 4 — Activar GitHub Pages

1. En tu repositorio, ve a **Settings** → **Pages** (panel izquierdo).
2. En **Source**, selecciona `Deploy from a branch`.
3. En **Branch**, elige `main` y carpeta `/ (root)`.
4. Haz clic en **Save**.

Después de unos minutos, tu sitio estará disponible en:

```
https://TU-USUARIO.github.io/portafolio/
```

> 💡 **Tip**: Si nombras el repositorio exactamente `TU-USUARIO.github.io`, la URL será simplemente `https://TU-USUARIO.github.io`.

---

## ✏️ Personalización rápida

| Qué cambiar | Dónde encontrarlo |
|---|---|
| Nombre y descripción | `index.html` → sección `#hero` y `#sobre-mi` |
| Foto de perfil | `<img src="...">` en la sección hero |
| Proyectos | `index.html` → sección `#proyectos` |
| Colores principales | `style.css` → variables `:root` |
| Email y redes | Sección `#contacto` y footer |

## 🌐 Dependencias (CDN — no requiere instalación)

- Bootstrap 5.3
- Bootstrap Icons 1.11
- AOS 2.3 (Animate On Scroll)
- Google Fonts (Playfair Display, DM Sans, DM Mono)
