# Tutorial: cómo publicar esta guía en tu GitHub (paso a paso)

La guía es un solo archivo `index.html` autocontenido (CSS, JavaScript y las imágenes de las cartas van dentro). No necesita instalación, build ni servidor: GitHub lo publica gratis con **GitHub Pages**.

## Paso 1 · Crear el repositorio

1. Entra a [github.com](https://github.com) con tu cuenta (si no tienes, regístrate gratis).
2. Clic en el botón **+** (esquina superior derecha) → **New repository**.
3. Nombre del repositorio: `carta-psicometrica` (o el que prefieras, sin espacios).
4. Marca **Public** (necesario para que Pages sea gratis) y clic en **Create repository**.

## Paso 2 · Subir los archivos

1. En la página del repositorio recién creado, clic en **uploading an existing file** (o **Add file → Upload files**).
2. Arrastra los **dos archivos** de la carpeta `carta-psicometrica`:
   - `index.html` (la guía completa)
   - `README.md` (la descripción del proyecto)
3. Clic en **Commit changes** (déjale el mensaje por defecto).

## Paso 3 · Activar GitHub Pages

1. En el repositorio: **Settings** (pestaña superior) → en el menú lateral, **Pages**.
2. En **Build and deployment → Source**, elige **Deploy from a branch**.
3. En **Branch**, selecciona `main` y la carpeta `/ (root)`, y clic en **Save**.

## Paso 4 · Abrir tu guía

1. Espera 1–2 minutos (Settings → Pages muestra un círculo verde cuando termina).
2. Recarga la página: aparece el enlace **`https://TU-USUARIO.github.io/carta-psicometrica/`**.
3. Ábrelo: ahí está la guía lista para compartir con tus estudiantes (funciona en PC, tablet y móvil).

## Paso 5 · Actualizarla más adelante

1. En el repositorio, entra al archivo `index.html` → lápiz ✏️ (Edit).
2. Pega el contenido de la nueva versión, **Commit changes**.
3. Pages se actualiza solo en 1–2 minutos. No toques Settings otra vez.

## Alternativa con Git (si prefieres línea de comandos)

```bash
git clone https://github.com/TU-USUARIO/carta-psicometrica.git
cd carta-psicometrica
# copia aquí index.html y README.md
git add .
git commit -m "Guía interactiva de la carta psicrométrica"
git push origin main
```

## Estructura de la carpeta

```
carta-psicometrica/
├── index.html    ← la guía (único archivo necesario)
├── README.md     ← descripción del proyecto
└── TUTORIAL-GITHUB.md ← este tutorial
```

**Nota:** si el repositorio ya tiene otro archivo `index.html` (por ejemplo de un proyecto anterior), la guía lo reemplaza al subirlo con el mismo nombre — eso es lo esperado.
