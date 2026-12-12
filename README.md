# 🍦 Historias automáticas de Instagram

Todos los días, a la hora que elijas, GitHub ejecuta `publicar.py`, que sube a Instagram las historias del día **sin que tengas que hacer nada**. También puede mandarte un correo con los mismos archivos para subirlos al estado de WhatsApp (WhatsApp no permite automatizarlos de forma oficial).

## ¿Qué se publica cada día?

```
contenido/
├── fechas/        ← historias para un día concreto
│   ├── 2026-12-24_1.jpg     (se publican todas las de esa fecha, en orden)
│   ├── 2026-12-24_2.mp4
│   └── 2026-12-31.jpg
└── rotacion/      ← relleno: los días sin nada en "fechas" se publica UNA de estas, rotando
    ├── cucurucho.jpg
    ├── sabores.jpg
    └── promo-2x1.mp4
```

- **Fotos:** `.jpg` (si tienes `.png`, conviértelas a JPG). **Videos:** `.mp4`, hasta 60 segundos.
- Medida ideal: **1080 × 1920** (vertical 9:16).
- Para agregar contenido, súbelo a la carpeta desde la web de GitHub: *Add file → Upload files*.

---

## Configuración (una sola vez, unos 30 minutos)

### 1. Crear el repositorio en GitHub
1. Crea una cuenta en github.com (gratis) y un repositorio nuevo **público**, por ejemplo `historias-heladeria`.
   > Tiene que ser público para que Instagram pueda descargar las fotos. Solo contiene tus fotos promocionales. Las claves van guardadas aparte, en secretos que nadie puede ver.
2. Sube todos estos archivos, incluida la carpeta oculta `.github`.

### 2. Conseguir el token de Instagram (no vence)
Tu Instagram ya es profesional y está vinculado a tu página de Facebook. Además:

1. Entra en **developers.facebook.com** → *Mis apps* → *Crear app* → tipo **Empresa (Business)** → vincúlala a tu portafolio comercial.
2. En **business.facebook.com** → ⚙️ *Configuración* → *Usuarios* → **Usuarios del sistema** → *Agregar* → nombre `publicador`, rol **Administrador**.
3. Con ese usuario seleccionado → **Asignar activos**:
   - *Páginas*: tu página → control total.
   - *Cuentas de Instagram*: tu cuenta → control total.
   - *Apps*: la app del paso 1 → control total.
4. Pulsa **Generar token** → elige la app → caducidad **Nunca** → marca estos permisos:
   `instagram_basic`, `instagram_content_publish`, `pages_show_list`, `pages_read_engagement`, `business_management`
5. Copia el token. **No lo compartas con nadie**: quien lo tenga puede publicar en tu cuenta.

### 3. Guardar los secretos en GitHub
En tu repositorio: *Settings → Secrets and variables → Actions → New repository secret*:

| Nombre | Valor | ¿Obligatorio? |
|---|---|---|
| `IG_TOKEN` | el token del paso 2 | ✅ Sí |
| `IG_USER_ID` | id de la cuenta de Instagram (solo si tienes varias) | No |
| `SMTP_USUARIO` | tu Gmail, para recibir el correo para WhatsApp | No |
| `SMTP_CLAVE` | una [contraseña de aplicación](https://myaccount.google.com/apppasswords) de Gmail (no tu contraseña normal) | No |
| `CORREO_DESTINO` | a dónde mandar el correo (por defecto, el mismo Gmail) | No |

En la pestaña **Variables** de esa misma pantalla puedes crear `ZONA_HORARIA` (ej. `America/Mexico_City`, `Europe/Madrid`). Por defecto es `America/Argentina/Buenos_Aires`.

### 4. Elegir la hora
En `.github/workflows/publicar.yml` cambia la línea `cron`. La hora va en **UTC**:

| Quieres publicar a las 10:07 en… | Línea |
|---|---|
| Argentina / Uruguay / Chile (verano) (UTC-3) | `cron: "7 13 * * *"` |
| Colombia / Perú / Ecuador (UTC-5) | `cron: "7 15 * * *"` |
| México (UTC-6) | `cron: "7 16 * * *"` |
| España (invierno UTC+1) | `cron: "7 9 * * *"` |

GitHub puede demorar la ejecución entre 5 y 30 minutos. Es normal.

### 5. Probar
En la pestaña **Actions** → *Publicar historias del día* → **Run workflow**:
1. modo `verificar`: debe decir `OK: token válido para @tu_cuenta`.
2. modo `simular`: muestra qué se publicaría hoy, sin publicar.
3. modo `publicar`: publica de verdad.

A partir de ahí se ejecuta sola todos los días.

---

## Si algo falla
- Si falla una publicación, GitHub te manda un **correo automático**. En `registro.csv` queda anotado qué se publicó cada día y los errores.
- Si lanzas la publicación otra vez el mismo día, **no se duplica**: solo se suben las historias que faltaban.
- **"Media download has failed" / problemas con videos:** suele pasar si el video es muy pesado o tiene un formato raro. Exporta en MP4 (H.264), 1080×1920 y menos de 60 s.
- **Error de token o permisos (código 190 o 10):** genera un token nuevo (paso 2) y reemplaza el secreto `IG_TOKEN`.
