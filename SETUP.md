# 🚀 Setup GitHub Pages - Bookidz Privacy Policy

**Todo está listo.** Solo necesitas 2 pasos:

---

## 📋 Paso 1: Crear Repositorio en GitHub (2 minutos)

1. Ir a: **https://github.com/new**
2. Completar:
   - **Repository name:** `bookidz-privacy`
   - **Description:** Privacy Policy for Bookidz iOS/Android app
   - **Public** ✅ (debe ser público para GitHub Pages)
   - ❌ NO marcar "Add a README file"
   - ❌ NO marcar "Add .gitignore"
   - ❌ NO marcar "Choose a license"
3. Click **"Create repository"**

**IMPORTANTE:** Copia la URL del repo que aparece después. Será algo como:
```
https://github.com/TU-USUARIO/bookidz-privacy.git
```

---

## 📤 Paso 2: Subir los Archivos (1 comando)

Abre Terminal en **esta carpeta** (`~/Desktop/bookidz-privacy`) y ejecuta:

```bash
# Reemplaza TU-USUARIO-GITHUB con tu usuario real de GitHub
git remote add origin https://github.com/TU-USUARIO-GITHUB/bookidz-privacy.git
git branch -M main
git push -u origin main
```

**Si te pide credenciales:**
- Username: Tu usuario de GitHub
- Password: NO uses tu password normal
  - Ve a: https://github.com/settings/tokens
  - Generate new token (classic)
  - Selecciona: `repo` scope
  - Copia el token y úsalo como password

---

## ⚙️ Paso 3: Activar GitHub Pages (2 minutos)

1. En tu repo de GitHub → **Settings**
2. Sidebar izquierdo → **Pages**
3. **Source:** Deploy from a branch
4. **Branch:** main
5. **Folder:** / (root)
6. Click **Save**
7. Esperar 2-3 minutos

---

## ✅ ¡Listo! Tus URLs serán:

**Inglés (para App Store Connect):**
```
https://TU-USUARIO-GITHUB.github.io/bookidz-privacy
```

**Español:**
```
https://TU-USUARIO-GITHUB.github.io/bookidz-privacy/privacy-es.html
```

---

## 📝 Copiar en App Store Connect

Una vez las URLs estén activas (2-3 minutos después del Paso 3):

**Support URL:**
```
https://TU-USUARIO-GITHUB.github.io/bookidz-privacy
```

**Privacy Policy URL:**
```
https://TU-USUARIO-GITHUB.github.io/bookidz-privacy
```

---

## ⚠️ IMPORTANTE: Actualizar Emails

Antes de que sea público, edita estos archivos y cambia los emails:

1. `index.html` → Buscar `privacy@bookidz.app` y `support@bookidz.app`
2. `privacy-es.html` → Buscar `privacy@bookidz.app` y `support@bookidz.app`
3. Reemplazar con tus emails reales
4. Volver a hacer commit y push:
   ```bash
   git add .
   git commit -m "Update contact emails"
   git push
   ```

---

## 🔧 Si Algo Sale Mal

**Error: "remote origin already exists"**
```bash
git remote remove origin
# Luego ejecuta de nuevo el comando git remote add origin...
```

**Error: "Permission denied"**
- Necesitas crear un Personal Access Token (ver Paso 2)

**Página no carga después de 10 minutos**
- Verifica que el repo sea público
- Verifica que GitHub Pages esté activado en Settings → Pages
- GitHub Pages URL aparecerá en Settings → Pages cuando esté listo

---

**¿Dudas?** Todo está preparado, solo necesitas ejecutar los comandos de arriba.
