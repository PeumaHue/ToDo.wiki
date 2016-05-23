## Cómo configurar un virtual host en el apache

1) Editar el archivo C:\Bitnami\wampstack-5.6.19-0\apache2\conf\httpd.conf , descomentando la línea Include conf/extra/httpd-vhosts.conf :

`# Virtual hosts`

`Include conf/extra/httpd-vhosts.conf`

2) Agregar al final del archivo C:\Bitnami\wampstack-5.6.19-0\apache2\conf\extra\httpd-vhosts.conf, las siguientes lineas:

`<VirtualHost *:8080>`

     ServerAdmin webmaster@dummy-host2.example.com

     DocumentRoot "[RUTA DEL REPOSITORIO DEL GIT]/yaftekun/app"

     ServerName yaftekun.local

 	<Directory "[RUTA DEL REPOSITORIO DEL GIT]/yaftekun/app">

 		AllowOverride All

 		Require all granted

 		Allow from all
 	</Directory>

     ErrorLog "logs/yaftekun.local-error.log"

     CustomLog "logs/yaftekun.local-access.log" common

 `</VirtualHost>`

3) Editar el archivo C:\WINDOWS\system32\drivers\etc\hosts (con permiso de administrador) agreando la siguiente línea al final:

`127.0.0.1 			yaftekun.local`

4) Reiniciar el apache.

5) Ingresar al eclipse y eliminar el proyecto (previo backup si habia cambios)

6) Seleccionar la opción File -> Import -> General -> Existing Projects into Workspace, seleccionar la ruta [RUTA DEL REPOSITORIO DEL GIT]/yaftekun/app y finish

7) Ir a Window -> Preferences -> PHP -> Servers -> Editar el Default PHP Web Server, cambiar la Base URL por http://yaftekun.local:8080 y Document Root por [RUTA DEL REPOSITORIO DEL GIT]\yaftekun\app , guardar cambios.

7) Abrir IE, ir a Herramientas -> opciones de internet -> Conexiones -> Configuración de LAN -> Opciones Avanzadas -> Excepciones, agregar yaftekun.local y guardar cambios