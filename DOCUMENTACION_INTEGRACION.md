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

Tras realizar la correción de estos errores, lo siguiente es acabar de configurar el servidor DNS y después acabar de aprovisionar ansible lo cual lo tenía pendiente. En mi caso, realizaré los pasos mínimos para configurar el servidor dns de forma correcta y no utilizaré el DNS  que se hizo en la práctica de DNS paso a paso para no mezclar prácticas y que no halla confusión. Creo que de esta forma queda más limpio

**7.1º SubPaso=>Configuración del servidor DNS=>**Para empezar, se debe de acceder a la máquina dns `vagrant ssh dns` y después se ejecutarán los comandos ` sudo apt update` y `  sudo apt install -y bind9 bind9utils bind9-doc` para actualizar e instalar bind9 y sus utilidades. Tras descargar BIND, se configurará para usar IPv4 y para ello se abrirá el archivo de configuración con el comando `sudo nano /etc/default/named` y se buscará la línea OPTIONS y se pondrá lo siguiente OPTIONS="-u bind -4 "tal y como se realizó en la práctica de dns paso a paso"

![Configuración para usar IPv4](Capturas/36ºfoto.png)

-Después se configurará named.conf.options pero primero se realizará una copia de seguridad "sudo cp /etc/bind/named.conf.options /etc/bind/named.conf.options.backup" por si algo causa fallos. Tras realizar la copia, se editará el archivo de configuración con el comando `sudo nano /etc/bind/named.conf.options` y una vez dentro del archivo, se escribirá el siguiente contenido como se hizo en la práctica de dns paso a paso:

![Contenido del archivo named.conf.options](Capturas/37ºfoto.png)

Tras acabar de editar el archivo anterior, se comprobará si ha habido algún error a nivel sintáctico y eso se comprobará con el comando `named-checkconf /etc/bind/named.conf.options` y al no salir nada como resultado de ejecución, significa que no se han encontrado errores. Después se reiniciará BIND9 con el comando `sudo systemctl restart named` y se comprobará el estado del servicio con `sudo systemctl status named` y como resultado de este último comando sale:

![sudo systemctl restart named y sudo systemctl status named](Capturas/38ºfoto.png)

Al encontrar la línea donde pone Active:active(running), se confirma que el servidor BIND9 se ha iniciado correctamente y que ahora es posible configurar la zona DNS. Dentro de dicha zona, estarán los nombres de las 3 máquinas:

- dns.raul.test(con dirección IP 192.168.57.5)
- negocio.raul.test(con dirección IP 192.168.57.7)
- ldap.raul.test(con dirección IP 192.168.57.8)

-Para declarar las zonas dns se usará el comando `sudo nano /etc/bind/named.conf.local` para acceder al archivo de configuración donde se configurarán la zona maestra y dentro de este se escribirá el siguiente contenido:

![Contenido de named.conf.local](Capturas/39ºfoto.png)

Esta configuración establece al servidor DNS como maestro de la zona raul.test e indica la ruta del archivo que contendrá los registros DNS de las máquinas virtuales. Después de crear la zona principal, se creará la zona de resolución directa donde se obtendrán las direcciones IP de los equipo a partir de sus nombres de dominio, es decir, se detectarán los nombres de dominio de las 3 máquinas a partir de su dirección IP. Para crear el archivo de zona se usará el comando `sudo nano /var/lib/bind/raul.test.dns` y el contenido de este archivo será el siguiente:

![Crear archivo de zona directa](Capturas/40ºfoto.png)

De esta forma se configurarán los registros SOA"informaci´pn adminisrtrativa de la zona" y NS"Identifica el servidor DNS de la zona", además de los registros A"Relaciona un nombre de dominio con una dirección IPv4." correspondientes a las tres máquinas virtuales de la infraestructura y tras crear dicha zona se realizará una comprobación con el comando `sudo named-checkzone raul.test /var/lib/bind/raul.test.dns` para comprobar que se aplico y creo correctamente y como resultado de ejecuciión sale OK mostrando así que se creo correctamente.

![Confirmación de la zona directa](Capturas/41ºfoto.png)

Tras declarar la zona directa, se declarará la zona inversa de la misma forma para qeu con la dirección ip de cada máquina se obtenga el nombbre de dominio. Para realizarlo, se declarará dicha zona en el archivo de configuración "named.conf.local" al igual que se hizo con la declaración de la zona directa y para ello nuevamenete se ejecuta `sudo nano /etc/bind/named.conf.local` y se agregará eñ siguiente contenido para declarar dicha zona:

![Declaración de la zona inversa](Capturas/42ºfoto.png)

De esta forma se añade la zona 57.168.192.in-addr.arpa, correspondiente a la red 192.168.57.0/24 permitiendo así que se puedan obtener los nombres de dominio de las máquinas virtuales a partir de sus direcciones. Al igual que se hizo con la zona directa, ahora será necesario crear el archivo de zona inversa donde  se configurarán los registros SOA y NS, además de los registros PTR"Asocia una dirección IP con un nombre de dominio." correspondientes a las tres máquinas virtuales. Dicho archivo se creará usando el comando `sudo nano /var/lib/bind/192.168.57.rev` y su contenido será el siguiente:

![Crear archivo de la zona inversa](Capturas/43ºfoto.png)

Después de acabar de crear este archivo, nueveamente se comprobará si hay algún error en la zona inversa y si BIND9 es capaz de leer dicho archivo y para hacerlo se usará el comando `sudo named-checkzone 57.168.192.in-addr.arpa /var/lib/bind/192.168.57.rev` y de iigual forma, como resultado de ejecución se obtiene OK.

![Confirmación de la zona inversa](Capturas/44ºfoto.png)

Tras haber declarado ambas zonas,  se realizará una xomprobación completa de BIND9 antes de reiniciar Apache y para ello se usará el comano `sudo named-checkconf` u se usará de esta forma para que afecte a todo el servidor dns y no solo a cada zona en particular para ver si todo es correcto. Como resultado de ejecución, no sale nada mostrando así que no hay errores de sintaxis generales ni errores en los archivos de configuración previamente creados. Una vez comprobada la sintaxis de la configuracióngeneral y de los archivos de las zonas directa e inversa, se reiniciará el servicio DNS usando el comando `sudo systemctl restart named`y después se comprobará el estado del servicio mediante el comando `sudo systemctl status named`. El resultado es el siguiente:

![Reinicio y estado del servidor dns](Capturas/45ºfoto.png)


Esto confirma que el servicio se encuentra activo y las zonas directa e inversa se han cargado correctamente. Como ahora el servidor DNS está funcionando, será necesario comprobar si realmente es capaz de traducir los nombres de las máquinas virtuales a sus correspondientes direcciones IP y para realizar dicha comprobación se usarán los siguinetes comandos:

- `dig @192.168.57.5 dns.raul.test` (máquina dns)
- `dig @192.168.57.5 negocio.raul.test` (máquina negocio)
-  `dig @192.168.57.5 ldap.raul.test` (máquina ldap)

dig es un comando que permite realizar consultas DNS y permitirá comprobar que el servidor DNS resuelve correctamente los nombres de dominio de las tres máquinas virtuales, devolviendo sus correspondientes direcciones IP. Como resultado de estros comandos sale lo siguiente:

![Uso de dig para consulta dns primera foto](Capturas/46ºfoto.png)
![Uso de dig para consulta dns segunda foto](Capturas/47ºfoto.png)

Este resultado de ejecución permite ver que las tres consultas de resolución directa han funcionado correctamente ya que las tres consultas realizadas han devuelto el estado NOERROR y las direcciones IP correspondientes a cada nombre de dominio mostrando así su funcionamiento. Después al igual que con la zona directa, se realizará una comprobación para ver si el servidor DNS también es capaz de obtener los nombres de dominio a partir de las direcciones IP, es decir, par ver si es capaz de detectar la zona inversa. Se usará de la misma forma el comando dig pero con ligeras diferencias para adaptarlo a la zona inversa"la diferencia principal es que se usará -x para indiar que se quiere realizar una consulta de resolución inversa.":

- `dig @192.168.57.5 -x 192.168.57.5` (máquina dns)
- `dig @192.168.57.5 -x 192.168.57.7` (máquina negocio)
-  `dig @192.168.57.5 -x 192.168.57.8` (máquina ldap)

Como resultado de ejecución sale lo siguiente:
 ![Uso de dig para consultaer la zona inversa](Capturas/48ºfoto.png)
 ![Uso de dig para consulta la zona inversa](Capturas/49ºfoto.png)

Error=>Cuando ejecuté los comandos para realizar la consulta al servidor dns para comprobar la zona inversa, algunas de las líneas en los resultados  de ejecución fueron:

- "NXDOMAIN"=>Indica que el nombre consultado no existe según la respuesta del servidor DNS.
- "ANSWER: 0"=>Muestra que no se obtuvo ningún registro PTR

Investigando el posible fallo, es posible que sea que BIND9 no está utilizando la zona inversa declarada. Para intentar buscar el error, se usará el comando `cat /etc/bind/named.conf.local` ya que permitirá comprobar si la declaración de la zona inversa quedó guardada correctamente y también se usará el comando `sudo named-checkconf -z` ya que con este se comprueba si BIND9 puede cargar las zonas maestras declaradas en su configuración. Como resultado de ejecución sale lo siguiente:

 ![Investigación del fallo](Capturas/50ºfoto.png)

Con este resultado se puede detectar el problema ya que el archivo named.conf.local solo tiene la declaración de la zona directa raul.test"no se guardó correctamente cuando se crró en pasos anteriores". Para solucionar el error, se accederá nuavemente al archivo como se hizo en su momento y se pondrá nuevamente el contenido exacto para declarar dicha zona. Trasa agregarla otra vez, se realizará nuevamente la comprobación y como resultado sale el siguiente:

 ![Comprobación de la redeclaración de la zona inversa](Capturas/51ºfoto.png)

Como ahora si aparece la zona inversa declarada, ahora si se podrán intentar hacer de nuevo las consultas usando dig pero antes de eso, se usará el comando `sudo systemctl restart named` para reiniciar BIND9 y usar todo con los nuevos cambios. Después se repetirán las consultas para la zona inversa. Como resultado de ejecución sale lo siguiente:

![Comprobación de la consulta usando dig en la zona inversa](Capturas/52ºfoto.png)
![Comprobación de la consulta usando dig en la zona inversa](Capturas/53ºfoto.png)

Esta vez las tres consultas han devuelto el estado NOERROR y los registros PTR correspondientes mostrando así que la resolución inversa del servidor DNS funciona correctamente, obteniendo los nombres de dominio a partir de las direcciones IP. 

Tras comprobar que tanto la zona directa e inversa pueden recibir consultas, ahora es necesario comprobar que otra máquina virtual puede realizar consultas al servidor DNS. Para ello, entraré en la máquina de negocio y se realizará una consulta con el comando `dig @192.168.57.5 ldap.raul.test` para comprobar que la máquina negocio puede comunicarse con el servidor DNS y obtener la dirección IP del servidor LDAP. 

Resultado de ejecución:
![comprobar que la máquina negocio puede comunicarse con el DNS y obtenr IP de LDAP](Capturas/54ºfoto.png)

Al igual que antes, la consulta devuelve el estado NOERROR y la dirección IP 192.168.57.8, correspondiente al servidor LDAP mostrando así que la máquina negocio puede comunicarse
correctamente con el servidor DNS. Tras estas comprobaciones, su subirán todos los cambios relacionados con el servidor dns a GitHub.

**7.2º SubPaso=>Completar el aprovisionamiento usando Ansible=>**Como especifique al inicio de la práctica, usaré Ansible para aprovisionar las máquinas y en primer lugar deb hacer ligeros cambios en el archivo VagrantFile ya que no tuve en cuenta en la creación de este que Ansible debe instalarse en el nodo de control"máquina donde se ejecutan los playbooks" y también es necesario usar ansible_local para ejecutar Ansible dentro de la máquina virtual y no en el propio Windows ya que Ansible no está disponible ne este. Con las modificaciones adecuadas, el VagrantFile completo quedaría así:

![VagrantFile completo con los detalles del aprovisionamiento](Capturas/55ºfoto.png)

Como se muestra en pantallas, solo se han modificado las líneas correspondientes al aprovisionamiento para que ansible no de problemas al intentar usarse en windows. Tras acabar de configurar correctamenete el VagrantFile, lo siguiente sería comenzar a crear los 3 playbooks"uno para cada máquina".

1.1Creación del dns-playbook.yml=>Para comenzar, se creará el archivo dns-playbook.yml desde ka carpeta raíz del proyecto junto a VagrantFile y el contenido de este archivO será el siguiente.

![Contenido del archivo dns-playbook.yml](Capturas/56ºfoto.png)

Como se puede observar, en primer lugar se utilizará `hosts: dns` para indicar que las tareas se ejecutarán sobre la máquina virtual DNS y `become: yes` para disponer de los permisos de administrador necesarios.

Dentro de `tasks` se utilizará el módulo `apt` para instalar los tres paquetes que instalamos anteriormente de forma manual (`bind9`, `bind9utils` y `bind9-doc`).

Mediante `state: present` se garantizará que los paquetes estén instalados, mientras que `update_cache: yes` permitirá actualizar la información de los repositorios antes de realizar la instalación.

Por último, se utilizará el módulo `service` para administrar el servicio `named`. Mediante `state: started` se garantizará que el servicio esté iniciado y mediante `enabled: yes` se permitirá que este se inicie automáticamente cada vez que arranque la máquina virtual.

De esta manera, se automatizará la instalación y activación del servidor DNS mediante Ansible, manteniendo la configuración manual de las zonas directa e inversa realizada anteriormente.

1.2Creación del ldap-playbook.yml=>Al igual que se hizo con el playbook de dns, se creará el archivo ldap-playbook.yml desde laa carpeta raíz del proyecto junto a VagrantFile y el contenido de este archivo será el siguiente.

![Contenido del archivo ldap-playbook.yml](Capturas/57ºfoto.png)

En este caso, se utilizará hosts: ldap para indicar que las tareas se ejecutarán sobre la máquina virtual LDAP. Mediante el módulo apt se instalarán los paquetes slapd y ldap-utils y mediante el módulo service se garantizará que el servicio slapd esté iniciado y se habilitará su inicio automático al arrancar la máquina virtual.

1.3 Creación del negocio-playbook.yml=>Se crea por última vez este archivo en la carpeta raíz del proyecto y su contenido será el siguiente:

![Contenido del archivo negocio-playbook.yml](Capturas/58ºfoto.png)

Como se puede observar, se utilizará hosts: negocio para indicar que las tareas se ejecutarán sobre la máquina virtual negocio. Con el módulo apt se instalará el paquete apache2 y con el módulo apache2_module, se habilitarán los módulos ldap y authnz_ldap, necesarios para la integración de Apache con LDAP. También se utilizarán notify y handlers para reiniciar Apache únicamente cuando se produzca algún cambio en la habilitación de dichos módulos. Finalmente, mediante el módulo service se garantizará que Apache esté iniciado y se habilitará su inicio automático al arrancar la máquina virtual.


Comprobación del aprovisionamiento=> Tras haber creado los playbooks necesarios, se van a intentar ejecutar para comprobar su funcionamiento y para ello se usará el comando `vagrant provision` en cada uno de los playbooks para que se realicen las tareas definidas en cada uno de los archivos.

![vagrant provision en dns](Capturas/59ºfoto.png)
![vagrant provision en ldap](Capturas/60ºfoto.png)
![vagrant provision en negocio](Capturas/61ºfoto.png)

-Tras realizar correctamente todos estos pasos, ya se puede iniciar correctamente las máquinas usando el vagrant up sin necesidad de incluir el --no-provision

![Ejecucuión correcta del vagrant up](Capturas/62ºfoto.png)

Después de reaslizar correctamente el aprovisionamiento, se subirá a GitHub todo el contenido.

-Comprobación de autorización por grupos=>Tras haber realizado la provisión de forma correcta, es necesario comprobar que un usuario LDAP válido que no pertenezca a webusers no pueda acceder a...
Para realizar esta prueba, se creará un segundo usuario de prueba sin añadirlo a webusers y se comprobará que Apache le deniega el acceso. Primero se deberá accder a la máquina de ldap `vagrant ssh ldap`  y después como se hizo para el usuario jdoe, se usará el comando `sudo slappasswd` para generar el hash de la contraseña para un usuario nuevo, la contraseña será bocadillo.

![hash para el nuevo usuario](Capturas/63ºfoto.png)

Después, se creará el archivo para el ususario de prueba el cuál será usuario_prueba.ldif. Este irá dentro de la carpeta files/ldif/ y su contenido será.

![Contenido del archivo usuario_prueba.ldif](Capturas/64ºfoto.png)

Lo siguiente es importar el segundo usuario al directorio LDAP y para ello se usará el comando `ldapadd -x -D "cn=admin,dc=raul,dc=test" -W -f /vagrant/files/ldif/usuario_prueba.ldif` y cuando pida la contraseña, se usará la del administrador y como resultado devuelve "adding new entry "uid=jsmith,ou=Usuarios,dc=raul,dc=test"". Después se comprobará la autenticación del segundo usuario con el comando `ldapwhoami -x -D "uid=jsmith,ou=Usuarios,dc=raul,dc=test" -W` y esta vez se usará la contraseña que se generó en el nuevo usuario.

![ldapwhoami -x -D "uid=jsmith,ou=Usuarios,dc=raul,dc=test con la contraseña del nuevo usuario](Capturas/64ºfoto.png)

Como se puede observar, el comando devuelve el DN del usuario jsmith, lo que permite comprobar que sus credenciales son válidas y que puede autenticarse correctamente en LDAP. Ahora se comprobará que Apache deniega el acceso a un usuario válido que no esté incluido en el atributo memberUid del grupo webusers y para ello primero tengo que meterme dentro de la máquina negocio y una vez dentro se usará el comando `curl -i -u jsmith http://192.168.57.7/privado/` para ver si Apache deniega el acceso a este usuario.

![Comprobación para ver si Apache rechaza al usuario](Capturas/64ºfoto.png)

Como se puede observar, el servidor Apache devuelve el código HTTP 401 Unauthorized a pesar de haber introducido las credenciales correctas del usuario jsmith.

Esto permite comprobar que no es suficiente con disponer de unas credenciales válidas en LDAP, sino que también es necesario estar incluido en el atributo `memberUid` del grupo webusers para acceder al recurso privado.

De esta manera, se comprueba el funcionamiento de la autenticación centralizada mediante LDAP y de la autorización por grupos.





