# Pasos que se realizarón para realizar la práctica LDAP:
### Alumnno=>Raúl Gorlat Castro🍓
### Curso=>2ºDAW A

**1ºPaso: Crear un repositorio nuevo en github=>** Como en prácticas anteriores, es imprescindible crear un repositorio nuevo. Dicho repositorio tendrá el nombre práctica-ldap. También, esta vez crearé directamente un readme.md de forma predeterminada.

![Creación del repositorio de GitHub](Capturas/1ºfoto.png)

**2ºPrimeros pasos de la práctica(Crear el archivo VagrantFile y subir a GitHub)=>** Tras crear el repositorio y clonarlo de forma local, se crea el archivo VagrantFile dentro de la carpeta generada. El contenido del VagrantFile será el siguiente:

![Crear VagrantFile](Capturas/2ºfoto.png)

Explicación y aclaración=> En este caso la práctica deja elegir realizar la provisión de cada máquina usando o bash o ansible. En mi caso,  he preferido usar ansible y por ello, el archivo VagrantFile tiene elementos de Ansible.
- Vagrant.configure(“2”)=>Establece la estructura de configuración de Vagrant
- cfg.vm.box=> Establece la imagen base de Debian que utilizarán la máquina virtual”debian/bookworm 64”.
- cfg.ssh.insert_key=false: Evita que va gran sustituya la clave SSH predeterminada facilitando las conexiones de ansible en el entorno de desarrollo
- vm.define=> permite definir cada una de las máquinas virtuales
- vm.hostname=> establece el nombre de host de cada máquina
- vm.network: private_network=>Configura una red privada con una dirección IP estática.
- vm.provision :ansible=>Indica que se utilizarán sensible para el aprovisionamiento de la máquina virtual
- ansible.playbook=> especifica el archivo PlayBook que se ejecutará después del arranque de la máquina virtual.

Como aprovisionamiento se establecerán los siguientes archivos: dns-playbook.yml”servidor dns”, negocio-playbook.yml”servidor web”, ldap-playbook.yml”servidor LDAP”.
Tras escribir el contenido de Vagrantfile, se sube a GitHub

![Subir a GitHub](Capturas/3ºfoto.png)

**3º Paso=>Instalación y Configuración Base de OpenLDAP=>**Tras haber creado el VagrantFile, ahora se podrá levantar la máquina ldap con los comandos `vagrant up` y `vagrant ssh ldap`.

Problema encontrado=>Cuando se ejecuto el comando vagrant up para ejecutar la máquina, hubo un problema debido a que uno de los mensajes fue "playbook does not exist on the host: C:/Users/raulg/Desktop/practica-ldap/dns-playbook.yml". 

![Primer error con vagrant up](Capturas/4ºfoto.png)

Esto es debido a que en la creación del VagrantFile, no se han creado los playbooks ya que eso se realizará en pasos posteriores "se deja el aprovisionamiento para más adelante". Por ello, tras investigar, se puede iniciar la máquina con el comando `vagrant up --no-provision` para ejecutar la máquina sin tener en cuenta el aprovisionamiento, es decir, los archivos .yml"los puse directamente en el VagrantFile para no tener que hacerlo más tarde".

![Nuevo comando de vagrant para ignorar el aprovisionamiento](Capturas/5ºfoto.png)

Tras usar el comando nombrado, la máquina arranca correctamente y tras eso, ya se puede ejecutar `vagrant ssh ldap`. Tras ejecutar dicho comando, todo funciona correctamente y sale vagrant@ldap"dentro de la máquina".
Una vez dentro de la máquina, se actualizarán los repositorios usando el comando `sudo apt update` y cuando acabe de actualizar, se instalará OpenLDAP y sus utilidades con el comando `sudo apt install -y slapd ldap-utils`. Cuando se ejecuta ell segundo comando nomnbrado, se solicita una contraseña la cual será ldap como se indica.

![Poner contrasñea](Capturas/6ºfoto.png)

Después de instalar OpenLDAP, toca reconfigurar el paquete slapd y para ello se usa el comando `sudo dpkg-reconfigure slapd` y nos servirá reconfigurar OpenLDAP y ajustar el nombredel dominio.

Configuración:
![sudo dpkg-reconfigure slapd 1](Capturas/7ºfoto.png)
![sudo dpkg-reconfigure slapd 2](Capturas/8ºfoto.png)
![sudo dpkg-reconfigure slapd 3](Capturas/9ºfoto.png)
![sudo dpkg-reconfigure slapd 4](Capturas/10ºfoto.png)
![sudo dpkg-reconfigure slapd 5](Capturas/11ºfoto.png)
![sudo dpkg-reconfigure slapd 6](Capturas/12ºfoto.png)

-Tras reconfigura el paquete slapd, toca verificar la estructura base creada ejecutando una búsqueda simple en el árbol LDAP (DIT). El comando que se debe de ejecutar es `sudo ldapsearch -Q -LLL -Y EXTERNAL -H ldapi:/// -b "dc=raul,dc=test"`. Con este comando se comprueba que la estructura base del árbol del directorio LDAP (DIT) se ha creado correctamente para el dominio.

Resultado:
![Creación del repositorio de GitHub](Capturas/13ºfoto.png)

-Este resultado confirma que la estructura base del directorio LDAP (DIT) se ha creado correctamente. Tras este paso, subo el commit de la documentación"esta vez lo estoy haciendo en el archivo Documentacion.md" y de todo lo realizado hasta ahora.
 
 Fallo cometido=>A la hora de subir las cosas a GitHub, intente inicialmente subir todo el contenido pero esto es erróneo ya que la carpeta vagrant genera archivos de forma automática y no se debe de subir a github, tras eso, subí lo demás correctamente

 ![Fallo y subir a GitHub](Capturas/14ºfoto.png)

Aunque no se vea en la captura, después se incluyo la carpeta vagrant en un gitignore y se subio a github.

**4º Paso=>Estructuración del Árbol de Directorio (DIT)=>**Se creará la estructura lógica organizativa usando archivos LDIF(LDAP Data Interchange Format). Para ello, primero se debe de crear el directorio files/ldif/ en la raiz del proyecto para almacenar los archivos de configuración. A su vez, dentro de files se crea la carpeta ldif y tras eso, se crea el archivo "files/ldif/unidades_organizativas.ldif" para definir las unidades organizativas.

![Contenido del archivo unidades_organizativas.ldif](Capturas/15ºfoto.png)

Después se deben de importar las unidades organizativas al servidor LDAP usando el archivo unidades_organizativas.ldif y para ello, se debe de accder a la máquina LDAP `vagrant ssh ldap` y después añadir las unidades organizativas usando el comando `ldapadd -x -D "cn=admin,dc=raul,dc=test" -W -f /vagrant/files/ldif/unidades_organizativas.ldif`

Resultado de ejecución:
![Ejecución del comando ldapadd -x -D "cn=admin,dc=raul,dc=test" -W -f /vagrant/files/ldif/unidades_organizativas.ldif](Capturas/16ºfoto.png)

Este resultado confirma que las dos unidades organizativas se han añadido correctamente al directorio LDAP. Después de esta comprobación, se creará el grupo webusers"grupo de usuarios de la aplicacion web", para hacer esto se creará el archivo files/ldif/grupos.ldif y el contenido de este es el siguiente:

![Contenido del archivo grupos.ldif](Capturas/17ºfoto.png)

Después se importará el grupo al directorio LDAP y para ello se ejecutará el comando `ldapadd -x -D "cn=admin,dc=raul,dc=test" -W -f /vagrant/files/ldif/grupos.ldif` en la máquina virtual LDAP.

Resultado de ejecución:
![Importar el grupo al directorio LDAP](Capturas/18ºfoto.png)

Este resultado muestra que el grupo webusers se ha importado correctamente al directorio LDAP. Tras esto, se sube todo el contenido a GitHub al haber acabado este apartado

![Importar el grupo al directorio LDAP](Capturas/19ºfoto.png)

**5º Paso=>Alta de Usuarios y Preparación para Autenticación=>**Para empezar este apartado, será necesario rea el archivo files/ldif/usuarios.ldif para registrar un usuario de prueba (jdoe) habilitado para autenticación centralizada. Para ello, creo el archivo usuarios.ldif dentro de la carpeta files/ldif/. El contenido que tendrá este archivo es el siguiente:

![Contenido del archivo usuarios.ldif](Capturas/20ºfoto.png)

Tras crear dicho archivo, crearemos una contraseña cifrada con el coomando `sudo slappasswd` (usa la palabra secret) e introduce el valor generado en el campo userPassword del archivo LDIF. Para ello, necesitaremos entrar en la máquina de LDAP y ejecutar dicho comando. Tras ejecutarlo, se pedirá que se introduzca una contraseña la cual será "secret".

![Generación del hash de la contraseña](Capturas/21ºfoto.png)

Tras haber generado el hash de la contraseña, será necesario editar el archivo de los usuarios ya que inicialmente en el campo userPassword se le colocó de forma predeterminada un ejemplo '{SSHA}0Bs40bJFDVuSa2gp7klo9g0VtjV86yuA', pero será necesario susituir este valor por el que ha generado el comando anterior, es decir, {SSHA}7F4zI7vy8iMt8cIJSgfnspaM1VO5pUYb.

Tras cambiar el campo, ahora podremos cargar el usuario en el servidor LDAP y para ello usaremos el comando `ldapadd -x -D "cn=admin,dc=raul,dc=test" -W -f /vagrant/files/ldif/usuarios.ldif` y cuando pida una contraseña, pondremos ldap.

Resultado de ejecución:

![Cargar un usuario en el servidor LDAP](Capturas/22ºfoto.png)

Tras haber autentificado al usuario, podemos comprobar que el proceso de autenticación  funciona correctamente con las credenciales del usuario jdoe ejecutando el comando `ldapwhoami -x -D "uid=jdoe,ou=Usuarios,dc=raul,dc=test" -W` y cuando pida la contraseña, se usará la contraseña del usuario y no la del administrador"sin quere primero puse la contraseña del administrador y dio un fallo, después puse la contraseña correcta y funcion satisfactoriamente"

![Comprobación de la autenticación](Capturas/23ºfoto.png)

Aunque tuve un pequeño error, así confimo que el servidor LDAP acepta las credenciales correctas y rechaza las incorrectas. Tras esto, se sube todo el contenido a GitHub nuevamente al haber acabado este apartado.

**6º Paso=>Integración de Apache con LDAP=>**En esta parte de la práctica, se protegerá una ruta de Apache y se validarán las credenciales de jdoe directamente contra LDAP. Esta comprobación demuestra autenticación centralizada para el sitio web y no configura el inicio de sesión del sistema operativo.

Para empezar este apartado, primero se creará el archivo ldap-reader.ldif dentro de la carpeta files/ldif/ con una cuenta de servicio que Apache utilizará para buscar usuarios. El contenido de este archivo será el siguiente:

![Contenido del archivo ldap-reader.ldif](Capturas/24ºfoto.png)

Después de crear el archivo, se generará el hash con el comando `sudo slappasswd` y se sustituirá el valor de userPassword "Como se hizo en pasos anteriores con usuarios.ldif". La diferencia es que esta vez, la contraseña será reader-secret. Nuevamente tras ejecutar el comando anterior, se generá una contraseña"el hash" y dicha contraseña se colocará en el campo userPassword en el archivo Idap-raeder.Idif.

Tras sustituir el valor del campo userPassword, se añadirá la cuenta de consulta al directorio desde la máquina virtual ldap y para ello, se usará el comando `ldapadd -x -D "cn=admin,dc=raul,dc=test" -W -f /vagrant/files/ldif/ldap-reader.ldif` y cuando pida la contraseña, se usará la del administrador "ldap".

Resultado de ejecución:
![Añadir la cuenta de consulta al directorio desde la máquina virtual ldap](Capturas/25ºfoto.png)

Este resultado muestra que la cuenta de servicio ldap-reader se ha añadido correctamente al directorio LDAP y ahora, se comprobará que la cuenta puede buscar al usuario de prueba y para ello se usará el comando `ldapsearch -x -D "cn=ldap-reader,dc=raul,dc=test" -W -b "ou=Usuarios,dc=raul,dc=test" "(&(objectClass=inetOrgPerson)(uid=jdoe))" dn uid` y esta vez, se usará la contraseña de la cuenta de consulta"reader-secret", no la del administrador ya que se quiere comprobar que la cuenta de consulta funciona de manera independiente de la cuenta administradora. 

Resultado de ejecución:
![Comprobación de que la cuenta puede buscar al usuario de prueba](Capturas/26ºfoto.png)

Después de esto, se comprobará que la cuenta puede leer el grupo usando el comando `ldapsearch -x -D "cn=ldap-reader,dc=raul,dc=test" -W -b "cn=webusers,ou=Grupos,dc=raul,dc=test" "(objectClass=posixGroup)" cn memberUid`. Con esta consulta se obtiene el nombre del grupo y el atributo memberUid, que identifica al usuario jdoe como miembro del grupo webusers y cuando solicite la contraseña, se reutilizará reader-secret ya que se intenta realizar una consulta con la cuenta ldap-reader, no con la cuenta administradora.

Resultado de ejecución:
![Comprobación de  que la cuenta puede leer el grupo](Capturas/27ºfoto.png)

Esta comprobación permite verificar que la cuenta ldap-reader puede consultar la información del grupo"devuelve correctamene el nombre del grupo y su miembro mediante memberUid."

Como ninguna de las búsquedas me ha generado fallos, no tengo que modificar los ACL y puedo pasar al siguiente paso el cuál es crear un recurso que se protegerá en la máquina negocio y para ello, debo de entrar en la máquina de negocio `vagrant ssh negocio`"Aclaración=>todavía queda pendiente completar el aprovisionamiento con Ansible".

Una vez dentro de la máquina de negocio, se ejecutará el comando `sudo install -d /var/www/html/privado` ya que con este se creará el directorio que se protegerá y después se ejecutará el comando `echo 'Acceso validado mediante LDAP.' | sudo tee /var/www/html/privado/index.html` el cual creará un index.html dentro del directorio privado y dentro de este, estará escrito "Acceso validado mediante LDAP":Este mensaje será el que vea el usuario autorizado al acceder al recurso privado.

Resultado de ejecución:
![Crear el directorio privado y un archivo index.html](Capturas/28ºfoto.png)

Después, se puede empezar a configurar Apache con autenticación básica LDAP y para se creará primero el archivo /etc/apache2/conf-available/ldap-auth.conf "En este archivo se configurará la autenticación mediante LDAP" y dentro de este se sustituirá el marcador por la contraseña elegida para ldap-reader. 

Error=>Cuando iva a crear el archivo, me di cuenta de que el directorio de configuración de Apache no existía ya que todavía no se ha realizado el aprovisionamiento con Ansible. Por ello, es necesario instalar Apache. Para ello, en la máquina negocio primero ejecuto `sudo apt update` para actualizarr la información de los repositorios y después ejecuto el comando `sudo apt install -y apache2` para instalar el servidor web Apache.

![Configurar Apache debido al error](Capturas/29ºfoto.png)

Tras este inciso, ya se puede continuar creando el archivo el archivo /etc/apache2/conf-available/ldap-auth.conf y para ello se usará el comando `sudo nano /etc/apache2/conf-available/ldap-auth.conf` dentro de la máquina virtual negocio. El contenido del archivo será el siguiente:

![Contenido del archivo ldap-auth.conf](Capturas/30ºfoto.png)

Con esta configuración, se restringe el acceso al recurso /privado utilizando autenticación básica LDAP. Este archivo no se subirá a GitHub ya que solo es para pruebas.

Tras crear el archivo ldap-auth.conf y escribir en el su contenido, se protegerá el archivo de configuración, se habilitará la configuración y se recargará Apache. Primero, se protegerá el archivo con el comando `sudo chmod 600 /etc/apache2/conf-available/ldap-auth.conf` ya que así se establecerán los permisos del archivo para proteger su contenido" contiene la contraseña de la cuenta de consulta". Después, se habilitarán los módulos LDAP de Apache con el comando `sudo a2enmod ldap authnz_ldap` ya que así se habilitan los modulos necesarios para integrar Apache con LDAP.  Después, se ejecutaría el comando `sudo a2enconf ldap-auth` para habilitar la configuración del archivo ldap-auth.conf que se creo para proteger el recurso privado mediante LDAP. Después, se ejecutará `sudo apache2ctl configtest` para comprobar que los archivos de configuración de Apache no contienen errores de sintaxis. Por último, tras realizar todos estos comandos, se ejecutará `sudo systemctl reload apache2` para aplicar la configuración de autenticación LDAP preparada y reiniciar Apache.

Tras recargar Apache, probaremos el acceso usando curl"usaré el comando que viene incluido", introduciendo la contraseña del usuario jdoe y para ello se usará el comando `curl -i -u jdoe http://192.168.57.7/privado/` dentro de la máquina negocio"cuando pida contraseña se usará secret".

Error=>Cuando ejecute el comando `curl -i -u jdoe http://192.168.57.7/privado/` me salió el siguiente error:

![Error curl](Capturas/32ºfoto.png)

Esto es debido a que curl no está instalado y para ello, usaré el comando `sudo apt install -y curl` para instalarlo. Tras instalarlo, pruebo nuevamente el comando `curl -i -u jdoe http://192.168.57.7/privado/` y como resultado de ejecución sale:

![Ejecutar curl -i -u jdoe http://192.168.57.7/privado/](Capturas/33ºfoto.png)

Este resultado confirma que Apache ha validado correctamente las credenciales del usuario mediante LDAP y ha autorizado su acceso al recurso privado.

Ahora, es necesario probar acceder con una contraseña no valida ya que Apache debe rechazar el acceso con un código HTTP 401 cuando se introduce una contraseña incorrecta. Para realizar esta comprobación, se ejecutará nuevamente `curl -i -u jdoe http://192.168.57.7/privado/` pero usando una contraseña no valida.

Resultado de ejecución:

![Ejecutar curl -i -u jdoe http://192.168.57.7/privado/ con contraseña incorrecta](Capturas/34ºfoto.png)
 
En esta ejecución se muestra que Apache ha rechazado correctamente las credenciales incorrectas"especialemente se muestra en la lñinea donde pone 401 Unauthorized".

**7º Paso=>Requisitos finales y evidencias=>**Primero, se debe de mostrar la consulta ldapsearch sobre el árbol completo del directorio ya que inicialmente solo puede mostrar en capturas anteriores únicamente la estructura base, porque todavía no se habían creado las unidades organizativas, ni el grupo ni los usuarios.

Para consultar el arbol completo, se usará el comando `sudo ldapsearch -Q -LLL -Y EXTERNAL -H ldapi:/// -b "dc=raul,dc=test"`

Resultado de ejecución:
![Ver el arbol completo](Capturas/35ºfoto.png)

El resultado muestra elementos clave como el dominio base"dc=raul",dc="test", el Grupo webusers o el usuario de prueba mostrando así que que las entradas creadas mediante los archivos LDIF se encuentran correctamente organizadas dentro del directorio LDAP

Error=>Un error que tuve al inicio fue que el .md donde está toda la documentación lo llamé Documentacion.md en lugar de DOCUMENTACION_INTEGRACION.md que es como debería haberse llamado desde el principio, por ello, le cambio el nombre y en el siguiente commit se actualizará dicho cambio. Tras corregir este error, subo los cambios GitHub



