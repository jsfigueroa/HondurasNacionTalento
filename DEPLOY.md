# 🚀 Instrucciones para Publicar en GitHub Pages

## Opción 1: Usando GitHub Desktop (Más Fácil)

1. **Instala GitHub Desktop** (si no lo tienes):
   - Descarga desde: https://desktop.github.com/
   - Instala y configura tu cuenta de GitHub

2. **Crea un nuevo repositorio en GitHub.com**:
   - Ve a https://github.com/new
   - Nombre del repositorio: `honduras-vision-hub` (o el nombre que prefieras)
   - Marca como **Public** (necesario para GitHub Pages gratuito)
   - **NO** marques "Add README" (ya tenemos uno)
   - Click en "Create repository"

3. **En GitHub Desktop**:
   - File → Add Local Repository
   - Selecciona la carpeta `honduras-vision-hub-main`
   - Si aparece un mensaje, click en "Create a Repository"
   - En la barra superior, click en "Publish repository"
   - Selecciona la organización/cuenta
   - Marca "Keep this code private" si prefieres privado (pero GitHub Pages gratuito requiere público)
   - Click en "Publish repository"

4. **Habilita GitHub Pages**:
   - Ve a tu repositorio en GitHub.com
   - Settings → Pages
   - En "Source", selecciona **"GitHub Actions"**
   - Guarda los cambios

5. **Espera el despliegue**:
   - Ve a la pestaña "Actions" en tu repositorio
   - Verás el workflow "Deploy to GitHub Pages" ejecutándose
   - Cuando esté completo (check verde), tu sitio estará en:
     `https://[TU_USUARIO].github.io/[NOMBRE_REPOSITORIO]/`

## Opción 2: Usando Git desde la Terminal

### Paso 1: Instala Git
- Descarga desde: https://git-scm.com/download/win
- Instala con las opciones predeterminadas

### Paso 2: Configura Git (solo la primera vez)
```bash
git config --global user.name "Tu Nombre"
git config --global user.email "tu-email@example.com"
```

### Paso 3: Crea el repositorio en GitHub.com
- Ve a https://github.com/new
- Nombre: `honduras-vision-hub` (o el que prefieras)
- Público o Privado (Pages gratis requiere público)
- **NO** agregues README, .gitignore o licencia (ya los tenemos)
- Click "Create repository"

### Paso 4: Inicializa Git y sube el código
Abre PowerShell o Terminal en la carpeta del proyecto y ejecuta:

```bash
cd honduras-vision-hub-main

# Inicializa Git (si no está inicializado)
git init

# Agrega todos los archivos
git add .

# Haz tu primer commit
git commit -m "Initial commit: Honduras Vision Hub"

# Agrega el repositorio remoto (reemplaza TU_USUARIO y NOMBRE_REPO)
git remote add origin https://github.com/TU_USUARIO/NOMBRE_REPO.git

# Sube el código
git branch -M main
git push -u origin main
```

### Paso 5: Habilita GitHub Pages
1. Ve a tu repositorio en GitHub.com
2. Settings → Pages
3. En "Source", selecciona **"GitHub Actions"**
4. Guarda

### Paso 6: Espera el despliegue
- Ve a la pestaña "Actions"
- El workflow construirá y desplegará tu sitio automáticamente
- URL final: `https://[TU_USUARIO].github.io/[NOMBRE_REPO]/`

## ✅ Verificación

Una vez desplegado, deberías ver:
- La página principal en: `https://[TU_USUARIO].github.io/[NOMBRE_REPO]/#/`
- La página de proyectos en: `https://[TU_USUARIO].github.io/[NOMBRE_REPO]/#/proyectos`
- La página de acompañamiento en: `https://[TU_USUARIO].github.io/[NOMBRE_REPO]/#/acompanamiento`

**Nota:** Las URLs usan `#` porque usamos HashRouter para compatibilidad con GitHub Pages.

## 🔄 Actualizaciones Futuras

Cada vez que hagas cambios:

```bash
git add .
git commit -m "Descripción de los cambios"
git push
```

El workflow se ejecutará automáticamente y actualizará el sitio en unos minutos.

## ❓ Problemas Comunes

**El sitio está en blanco:**
- Espera unos minutos después del push (el build toma tiempo)
- Verifica que el workflow haya terminado en la pestaña "Actions"
- Asegúrate de que GitHub Pages esté configurado en "GitHub Actions"

**Error 404 en las rutas:**
- Normal, estamos usando HashRouter con `#`
- Las URLs correctas son: `/#/proyectos`, `/#/acompanamiento`

**El workflow falla:**
- Verifica que tengas el archivo `.github/workflows/deploy.yml`
- Asegúrate de que el repositorio tenga permisos para GitHub Pages activados
