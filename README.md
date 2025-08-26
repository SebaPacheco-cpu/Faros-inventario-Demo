# Faros · Gestión de Existencias — Demo (Static Web App)

Inventario de **equipos médicos (diálisis)** con **CRUD**, KPIs, búsqueda/filtros, importación/exportación CSV y **login de prueba**.  
Frontend **100% estático** (HTML+CSS+JS en un solo `index.html`). Ideal para **Azure Static Web Apps (Plan Free)**.

---

## 📁 Estructura
```
/
├─ index.html                 # App completa (UI, lógica, estilos, logo embebido)
└─ staticwebapp.config.json   # Configuración de Azure SWA (acceso público)
```

> **Importante**: ambos archivos van en la **raíz** del repositorio.

---

## 🚀 Deploy en Azure Static Web Apps

### 1) Subir archivos a GitHub
1. Crea un repo en GitHub (p.ej. `faros-inventario-demo`).
2. Sube `index.html` y `staticwebapp.config.json` a la **raíz** del repo.

### 2) Crear la Static Web App en Azure
1. Entra a **Azure Portal** → busca **Static Web Apps** → **Create**.
2. Completa:
   - **Name**: `faros-inventario` (o el nombre que prefieras)
   - **Region**: South America (Brazil) (recomendado por latencia)
   - **Plan**: **Free**
   - **Deployment source**: **GitHub**
   - Conecta tu GitHub y elige el repo/branch.
   - **Build presets**: **Custom**
   - **App location**: `/`
   - **Output location**: `/`
3. Azure creará un **workflow de GitHub Actions** automáticamente y hará el primer deploy.

### 3) URL pública
Al terminar, tendrás una URL pública HTTPS, por ejemplo:
```
https://faros-inventario.azurestaticapps.net
```
Comparte ese link con tus clientes.

---

## 🔐 Acceso y autenticación
- Esta demo es **pública**. El archivo `staticwebapp.config.json` permite **roles `"anonymous"` y `"authenticated"`**, por lo que **no se exige login real** en Azure.
- La pantalla de **login incluida en `index.html` es de prueba** (cliente). Acepta **cualquier correo y contraseña** para "entrar". No hay backend; los datos se guardan en `localStorage` del navegador.

Si más adelante quieres **exigir SSO corporativo (Microsoft Entra ID)**, cambiaremos `staticwebapp.config.json` y habilitaremos el proveedor desde Azure.

---

## 🧩 Funcionalidades clave
- **Dashboard KPIs**: total, disponibles, en uso, en reparación.
- **CRUD** con modal: crear, ver, editar, eliminar.
- **Búsqueda + Filtros (estado/ubicación) + Orden + Paginación**.
- **Importar/Exportar CSV** (mapea columnas habituales: `code`, `name`, `serial`, `location`, `status`, `nextMaint`, `notes`).
- **Persistencia local** con `localStorage` (no servidor).

---

## ▶️ Probar en local
Abre `index.html` con doble clic en tu navegador. No se requiere servidor.

---

## 🎨 Colores corporativos
La paleta (azul → celeste → blanco) está definida en variables CSS dentro de `index.html`:
```css
:root{
  --bg1:#ffffff; --bg2:#eaf6ff; --bg3:#cfeeff;
  --card:#ffffff; --border:#e6eef6;
  --text:#0f172a; --muted:#667085;
  --blue:#2563eb; --celeste:#46d2ff; --accent:#3b82f6;
}
```
Puedes ajustarlas para que coincidan con tu branding exacto.

---

## ❓ FAQ

**¿Qué archivo subo a GitHub?**  
Sube **`index.html`** y **`staticwebapp.config.json`** a la **raíz** del repo.

**¿Para qué sirve `staticwebapp.config.json`?**  
Le dice a Azure que tu sitio es público y define reglas de rutas/roles. En esta demo permite acceso **anónimo**.

**¿El login pide usuario real?**  
No. Es **solo de prueba** y acepta cualquier correo/contraseña. Sirve para simular el flujo en demo.

**¿Dónde quedan mis datos?**  
En el navegador del usuario (**localStorage**). No hay backend.

**¿Puedo cargar mis equipos desde Excel/CSV?**  
Sí, usa **Importar CSV**. La app detecta columnas comunes; si hay cabeceras distintas, intenta mapear (`codigo`/`código`, `ubicacion`/`ubicación`, etc.).

**¿Cómo agrego dominio propio (ej. `inventario.faros-gestion.cl`)?**  
En Azure Static Web Apps → **Custom domains** → agrega el dominio y sigue las instrucciones DNS (CNAME).

---

## 🛠 Troubleshooting
- **No veo cambios tras editar `index.html`**: confirma que hiciste *commit* y que el workflow de GitHub Actions terminó **en verde**. Forzar un cambio y volver a commitear dispara un nuevo deploy.
- **404 en rutas**: esta app es de una sola página; `staticwebapp.config.json` ya enruta `/*` a contenido estático. Mantén ambos archivos en la raíz.
- **Fuentes/íconos**: todo está embebido, no hay dependencias externas.

---

## 📄 Licencia
Uso interno para demo con clientes. Ajusta según políticas de tu empresa.

---

## 📸 Capturas rápidas

![Login de prueba](captura_login.png)

![Dashboard + CRUD](captura_dashboard.png)

---

## 📦 CSV de ejemplo
Puedes importar este archivo para poblar la tabla con datos de muestra:

- **[equipos_demo.csv](equipos_demo.csv)**
