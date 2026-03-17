# Manual de Instalación — App Pedidos GrupoMark
 
---
 
## Antes de empezar
 
Para instalar la app necesitás tener a la mano la memoria USB con la carpeta **pedidos-app**, la IP y API Key del Dolibarr, y conexión a internet para crear la cuenta de GitHub. Todo el proceso tarda unos 20-30 minutos la primera vez.
 
---
 
## Instalar Visual Studio Code
 
Entrá a **code.visualstudio.com** y descargá la versión para Mac. Cuando termine la descarga, abrí el archivo y arrastrá VS Code a la carpeta de Aplicaciones. Listo, ya podés abrirlo.
 
---
 
## Verificar que Git está instalado
 
En Mac, Git casi siempre ya viene instalado. Para verificarlo, abrí la Terminal (podés buscarla con Cmd + Espacio y escribir "Terminal") y escribí `git --version`. Si te aparece un número de versión como `git version 2.39.0` ya está todo bien. Si no está instalado, Mac te va a pedir instalar las Xcode Command Line Tools — solo dale aceptar y esperá que termine.
 
---
 
## Crear cuenta en GitHub
 
Entrá a **github.com** y creá una cuenta nueva con tu email. Verificá el correo cuando te llegue el mensaje de confirmación. Esta cuenta es donde va a vivir el código de la app.
 
---
 
## Abrir el proyecto desde la memoria
 
Conectá la memoria USB a la computadora y copiá la carpeta **pedidos-app** al Escritorio. Después en VS Code andá a **File → Open Folder**, seleccioná la carpeta que acabás de copiar y dale Open. En el explorador de la izquierda deberías ver todos los archivos: `index.html`, `app.js`, `style.css`, `manifest.json`, `sw.js` y los íconos.
 
---
 
## Cambiar las credenciales de Dolibarr
 
Este es el paso más importante. En el explorador de VS Code hacé click en el archivo **app.js** para abrirlo. Presioná **Cmd + F** para abrir la búsqueda y escribí `DOLIBARR_URL`. Te va a llevar directo a estas dos líneas:
 
```javascript
const DOLIBARR_URL = 'http://192.168.1.115/dolibarr/api/index.php';
const DOLAPIKEY = 'qYjDhKFcO4nJ';
```
 
Reemplazalas con la IP y API Key del Dolibarr de tu empresa:
 
```javascript
const DOLIBARR_URL = 'http://TU-IP:TU-PUERTO/api/index.php';
const DOLAPIKEY = 'TU-API-KEY';
```
 
Guardá el archivo con **Cmd + S**.
 
---
 
## Configurar Git y subir a GitHub
 
Abrí la Terminal integrada de VS Code con **Terminal → New Terminal** y escribí estos comandos uno por uno:
 
```
git config --global user.name "Tu Nombre"
```
```
git config --global user.email "tu@email.com"
```
```
git add .
```
```
git commit -m "primer commit"
```
 
Después de eso, hacé click en el ícono de **Source Control** en la barra izquierda (parece una rama con círculos), luego click en **Publish to GitHub** y seleccioná **Publish to GitHub public repository**. VS Code te va a pedir que inicies sesión en GitHub con tu cuenta — seguí los pasos y cuando termine ya tenés el código en GitHub.
 
---
 
## Activar GitHub Pages
 
Entrá a **github.com** con tu cuenta, abrí el repositorio que se acaba de crear y andá a **Settings**. En el menú izquierdo buscá **Pages**, en el campo **Branch** seleccioná **main** y dale **Save**. Esperá unos 2 minutos y GitHub te va a dar la URL pública de la app, algo así:
 
```
https://tu-usuario.github.io/pedidos-app
```
 
Guardá esa URL — es la dirección de la app que le vas a dar a los vendedores.
 
---
 
## Instalar en Android
 
Abrí **Google Chrome** en el teléfono y entrá a la URL de la app. Chrome te debería mostrar un banner en la parte de abajo que dice **"Instalar GrupoMark Pedidos"** — dale instalar y listo. Si el banner no aparece solo, tocá los **3 puntitos** en la esquina superior derecha de Chrome y buscá la opción **Instalar app** o **Agregar a pantalla de inicio**.
 
Después de instalarla, el ícono naranja GM va a aparecer en la pantalla de inicio del teléfono y la app se va a abrir en pantalla completa sin la barra del navegador, exactamente como una app normal.
 
---
 
## Instalar en iPhone
 
En iPhone la instalación tiene que hacerse desde **Safari** — no funciona desde Chrome. Abrí Safari, entrá a la URL de la app, tocá el botón de **compartir** (el ícono de caja con una flecha hacia arriba en la parte de abajo), buscá la opción **Agregar a pantalla de inicio** y confirmá tocando **Agregar**. El ícono va a aparecer en la pantalla de inicio igual que en Android.
 
---
 
## Sincronizar productos por primera vez
 
Para que los vendedores tengan los productos y clientes en el teléfono, la primera sincronización hay que hacerla en la oficina. El teléfono tiene que estar conectado al **WiFi de la empresa** y la computadora con Dolibarr tiene que estar encendida con Docker corriendo.
 
Abrí la app, tocá el botón **"Actualizar productos y clientes"** y esperá que termine. Cuando finalice, todos los productos y clientes quedan guardados en el teléfono y ya se pueden usar en cualquier lugar, con o sin internet.