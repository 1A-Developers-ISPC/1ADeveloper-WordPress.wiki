* Instalar y configurar el entorno local con XAMPP.
* Instalar phMyAdmin
* Descargar e instalar WordPress.
* Configurar el título del sitio como "1ADevelopers".
* Crear un usuario administrador en WordPress con una contraseña segura.
* Almacenar la contraseña de forma segura en un documento compartido únicamente con los miembros del grupo.
* Compartir el acceso con la cuenta institucional según las directrices del proyecto.

[Link Captura de Imágenes del proceso de Instalación](https://drive.google.com/drive/folders/1H5lUPH9DaLSjPDI6OiH2zfOIjGTazLH_?usp=sharing)

# 📒 Registro de instalación y configuración de XAMPP + MySQL + WordPress

---

## 1️⃣ Instalación de **XAMPP**
1. Descarga XAMPP desde la página oficial: 👉 [https://www.apachefriends.org/es/download.html](https://www.apachefriends.org/es/download.html).  
   ![Descarga de XAMPP](https://cdn.wedevs.com/uploads/2020/08/xampp-installation.jpg)

2. Ejecuta el instalador. Durante la instalación selecciona los módulos necesarios:
   - **Apache**
   - **MySQL** (se instala como **MariaDB**, pero funciona igual)
   - **PHP**
   - **phpMyAdmin**  

   > Los demás módulos (Perl, Tomcat, etc.) no son necesarios para WordPress.

3. Finaliza la instalación y abre el **Panel de Control de XAMPP**.  
   ![Panel de XAMPP](https://phppot.com/wp-content/uploads/2013/04/xampp-control-panel.jpg )

---

## 2️⃣ Configuración de **MySQL en XAMPP**
Si ya tienes otra instalación previa de MySQL en tu PC, puede haber **conflictos de puertos (3306)**.  

### Cambiar el puerto de MySQL en XAMPP:
1. Abre el **Panel de Control de XAMPP** → botón **Config** en la línea de MySQL → selecciona **my.ini**.  
2. Busca la línea:
   ```
   port=3306
   ```
   y cámbiala a, por ejemplo:
   ```
   port=3307
   ```
3. Guarda y reinicia el servicio MySQL en XAMPP.  

⚠️ Importante: si cambias el puerto, phpMyAdmin también debe actualizarse:
1. En el Panel de Control de XAMPP → botón **Config** (esquina superior derecha) → selecciona **phpMyAdmin (config.inc.php)**.  
2. Busca:
   ```php
   $cfg['Servers'][$i]['host'] = '127.0.0.1';
   ```
   y agrega el puerto:
   ```php
   $cfg['Servers'][$i]['host'] = '127.0.0.1:3307';
   ```

Ahora MySQL de XAMPP correrá en **3307** y no interferirá con la instalación previa.

---

## 3️⃣ Crear la base de datos para WordPress
1. Inicia **Apache** y **MySQL** en el Panel de XAMPP.  
2. Abre en tu navegador:  
   ```
   http://localhost/phpmyadmin/
   ```
3. Crea una base de datos nueva, por ejemplo:  
   - Nombre: **wordpress_db**
   - Codificación: **utf8_general_ci**  

![phpMyAdmin crear base](https://wpmudev.com/blog/wp-content/uploads/2019/03/phpMyAdmin_Create_Database.png)

---

## 4️⃣ Instalación de **WordPress en XAMPP**
1. Descarga WordPress desde: 👉 [https://es.wordpress.org/download/](https://es.wordpress.org/download/)  
2. Descomprime la carpeta `wordpress` y cópiala dentro de:
   ```
   C:\xampp\htdocs\
   ```
   (Puedes renombrarla a `nombredetusitio` para acceder más fácil).  

3. En el navegador, abre:
   ```
   http://localhost/nombredetusitio
   ```

4. Aparecerá el asistente de instalación de WordPress:
   - Selecciona idioma
   - Introduce los datos de la base creada:
     - **Database Name**: `wordpress_db`
     - **User**: `root`
     - **Password**: *(vacío si no configuraste contraseña en phpMyAdmin)*  
     - **Database Host**: `127.0.0.1:3307` (si cambiaste el puerto)  

   ![Instalador WP](https://cdn.wedevs.com/uploads/2019/03/WordPress-on-localhost-3.png)

---

## 5️⃣ Configuración inicial de **WordPress**
1. Una vez que WordPress se conecte a la base de datos, pedirá crear un **usuario administrador**:
   - **Título del sitio**: "Mi sitio en local"
   - **Usuario**: `admin`
   - **Contraseña segura**: (elige una fuerte)
   - **Correo electrónico**: tu email
   - Marca la opción **No permitir indexar este sitio en motores de búsqueda** (como es local, no hace falta indexarlo).  

2. Accede al panel de administración:  
   ```
   http://localhost/miwordpress/wp-admin
   ```
   ![Dashboard WordPress](https://cdn.wedevs.com/uploads/2019/03/WordPress-on-localhost-7.png)

---

## ✅ Resultado final

- **XAMPP instalado** en local
- **MySQL configurado en puerto diferente (si es necesario)**
- **Base de datos creada**
- **WordPress funcionando** sin conflictos
- **Usuario administrador** creado


