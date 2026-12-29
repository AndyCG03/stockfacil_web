<p align="center">
  <img src="https://raw.githubusercontent.com/AndyCG03/andy_clemente_portfolio/main/public/projects/card-stockfacil.webp" alt="StockFácil Web" width="100%">
</p>

<h1 align="center">StockFácil Web</h1>

<p align="center">Sitio de promoción y panel de claves de acceso de la app StockFácil</p>

Sitio de promoción de la app StockFácil, con un panel de administración
para generar y gestionar claves de acceso que se entregan manualmente.

## Stack

- Node.js + Express
- EJS (vistas renderizadas en servidor, sin frontend framework)
- SQLite (`better-sqlite3`) para persistencia de claves y del usuario admin
- Sesiones con `express-session` + contraseña hasheada con `bcryptjs`

No requiere ninguna base de datos externa: todo corre con un solo archivo SQLite local (`db/stockfacil.db`), que se crea automáticamente al arrancar.

## Cómo correr el proyecto

```bash
npm install
cp .env.example .env
```

Editar `.env` y definir:

- `SESSION_SECRET`: un string largo y random (`openssl rand -hex 32`).
- `ADMIN_USERNAME` / `ADMIN_PASSWORD`: las credenciales del panel de administración. **Se usan solo la primera vez que arranca el servidor**, para crear el usuario admin en la base de datos (después el password queda hasheado y cambiar el `.env` no lo modifica).

Luego:

```bash
npm start
```

- Sitio público: http://localhost:3000
- Panel de administración: http://localhost:3000/admin

## Descarga de la aplicación Android

La landing incluye una sección preparada para distribuir el APK. Configura estas variables en `.env` cuando tengas una versión firmada:

```env
ANDROID_APK_URL=https://github.com/usuario/repositorio/releases/download/v1.0.0/stockfacil.apk
ANDROID_APP_VERSION=1.0.0
ANDROID_APK_SIZE=24 MB
ANDROID_APK_SHA256=hash_sha256_del_archivo
```

Si `ANDROID_APK_URL` está vacío, la web muestra el botón desactivado “Descarga próximamente”.

## Cómo funciona la generación de claves

1. Entra a `/admin` con el usuario y contraseña definidos en `.env`.
2. En "Generar nuevas claves" elige cuántas claves crear (hasta 100 por vez) y opcionalmente una nota (por ejemplo, el nombre del negocio al que se la entregarás).
3. Cada clave tiene el formato `SF-XXXX-XXXX`, generada con un alfabeto sin caracteres ambiguos (sin `0`/`O`, sin `1`/`I`) para que sea fácil de transcribir a mano.
4. Cada clave tiene un estado: `disponible` → `entregada` → `activada`, o `revocada` si quieres invalidarla. Puedes cambiar el estado manualmente desde la tabla.
5. El botón "Copiar" junto a cada código la copia al portapapeles para pegarla en un mensaje.

**Importante**: este sitio genera y administra las claves, pero **no valida automáticamente contra la app StockFácil** (la app no tiene conexión a internet, así que no puede consultar este servidor). El flujo pensado es:

1. Genera la clave aquí.
2. Se la das manualmente a la persona (por WhatsApp, en persona, etc.).
3. Lleva el registro de la clave entregada usando la columna "Nota" y el cambio de estado a "Entregada"/"Activada".

La aplicación puede validar la clave mediante `POST /api/activate` enviando `{ "apiKey": "SF-XXXX-XXXX" }`. Una respuesta `200` confirma que puede activarse; `404` indica que no existe y `409` que no está disponible.

## Estructura

```
stockfacil-web/
  db/
    database.js     # conexión SQLite + creación del admin por defecto
    claves.js        # lógica de generación y gestión de claves
  middleware/
    auth.js           # protección de rutas de administración
  routes/
    public.js         # landing page
    admin.js           # login, dashboard, generar/cambiar estado/eliminar claves
  views/
    index.ejs            # landing
    admin/login.ejs
    admin/dashboard.ejs
    404.ejs
  public/
    css/
      base.css           # variables de diseño y reset
      landing.css         # estilos de la landing (incluye el motivo animado del logo)
      admin.css            # estilos del panel de administración
    img/logo.png
  server.js
```

## Seguridad — antes de poner esto en producción

- Cambiar `SESSION_SECRET` y las credenciales de `.env` por valores propios (no dejar los de ejemplo).
- Servir el sitio detrás de HTTPS (por ejemplo, con un proxy como Nginx o directamente en un hosting que provea TLS). Las cookies de sesión no tienen `secure: true` activado por defecto porque eso requiere HTTPS; si vas a exponer el sitio en internet, activarlo en `server.js`.
- Considerar agregar rate-limiting al login de administración (por ejemplo con `express-rate-limit`) para evitar intentos de fuerza bruta contra la contraseña.
- Hacer backup periódico de `db/stockfacil.db` (contiene el historial completo de claves generadas).

---

<p align="center">
  <sub>Desarrollado por <a href="https://andyclemente.com"><b>Andy Clemente Gago</b></a><br>
  <a href="https://andyclemente.com">andyclemente.com</a> · <a href="https://github.com/AndyCG03">GitHub</a> · <a href="https://www.linkedin.com/in/andy-clemente-gago/">LinkedIn</a></sub>
</p>
