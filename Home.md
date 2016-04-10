## HERRAMIENTAS COLABORATIVAS 
                                 
UNIVERSIDAD AUTÓNOMA DE CHIHUAHUA  
UTILIDADES Y HERRAMIENTAS DE S.L.  
MARTHA ALICIA CASTRO JURADO  
MATRICULA:306274  

### 1. DESARROLLO DEL PROYECTO FINAL  
Para el trabajo final se desarrollo el proyecto que se encuentra en la siguiente liga: http://guides.rubyonrails.org/getting_started.html, para levantar el servidor se creó una máquina virtual de Ubuntu Ruby on Rails on 14.04 con memoria Ram de 1GB y 30 GB de capacidad en www.digitalocean.com.  
Una vez creada la máquina virtual se configuro un blog como proyecto Rails, para esto, se realizaron los siguientes pasos:

Para empezar se abrió la terminal de Ubuntu para la codificación, para realizar esta acción seleccionamos la opción **Access** **Console** de la sección **More**. Después iniciamos con la configuración del proyecto Rails.  
 
**Verificación o instalación de las Rails** mediante la siguiente línea de código  
 **ruby -v**    
nos mostrará la versión de ruby instalada   
_ruby 2.2.1p85 (2015-02-26 revision 49769)[x86_64-linux]_  

Mediante el siguiente comando verificaremos si se realizó correctamente la instalación de Ruby  
**sqlite3 --version**  
este comando arrojo la siguiente línea  
3.8.2 2013-12-06 14:53:30   

Los siguientes comandos nos indicarán la versión de rails que se encuentra instalada  
**gem install rails**    
**rails --version** 
nos arroja la versión de rails con la cual se está trabajando  
**rails 4.2.6**  

**Creación del blog**  

Para crear el blog tecleamos las siguientes líneas de comandos  
**rails new blog**  

**cd blog**  

**Servidor web**     

Para ver la aplicación Rails funcionando, es necesario iniciar el servidor, esto lo haremos mediante la siguiente línea de comando.  
**bin/rails server**  

Para verificar que el servidor este funcionando unicamente tecleamos http://localhost:3000 en el navegador web.  

**SITIO DE CONTROL**  
Para la segunda parte del proyecto, se alojo el código del blog en un sitio de control de versiones, en este caso, GitHub. Se utilizaron las bondades de GitHub para llevar a cabo la utilización de los sitios de control de versiones y el desarrollo de wiki, ya que GitHub es un hosting web. Para esto lo primero que tenemos que hacer es ingresar a http://github.com, autentificandonos con nuestro usuario.  
Nos vamos a la sección de Create new reposity, le damos un nombre a nuestro repositorio, agregamos una descripción, indicamos si deseamos que sea público o privado, ya por último presionamos el botón de Create Repository.  
Una vez hecho esto vamos a subir los archivos del blog creado en la máquina virtual de DigitalOcean, para esto, primero debemos descargar los archivos de la página del servidor Ubuntu.  
Este paso lo realizaremos mediante el gestor de FTP FIlezilla, abrimos una terminal de Filezilla, colocamos la ip del servidor, el nombre del usuario y la contraseña, así como el puerto por medio del cual se hará la conexión, en este caso se utilizó el puerto 22, despues de realizar estos pasos se establece la conexión entre la máquina virtual de DigitalOcean y nuestra pc.  
Bajamos los archivos que se generaron del blog y los guardamos en nuestro equipo de cómputo, ya que debemos subirlos al repositorio de Github.  

Una vez abierto Github vamos a poner el repositorio en la máquina virtual, para esto, vamos a dar click en el +, seleccionamos el repositorio, presionamos el botón de Clone y damos click en el icono Clone, se abrirá una ventana en donde debemos seleccionar el lugar donde deseamos que se guarde el repositorio.  
Vamos a copiar en la carpeta que se creo los archivos de la página que desarrollamos en DigitalOcean, automáticamente Github reconoce los archivos agregados, pero debemos aplicar los cambios, esto lo hacemos colocando un título en Summary y presionando el botón Commit to master, ya para terminar sincronizamos el repossitorio que esta remoto (Github), presionando el botón Sync.  

Github nos ofrece la opción de desarrollar un wiki, para esto, seleccionamos el repositorio en el cual queremos alojar nuestra wiki, una vez que hemos accedido al repositorio deseado,debemos seleccionar la opción donde wiki.  
El siguiente paso es crear la primera página, presionando el botón New Page y poniendole un nombre, despues ya podemos empezar a editar la wiki








   








  
