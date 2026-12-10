# Pasos que se realizarón para realizar la práctica LDAP:
### Alumnno=>Raúl Gorlat Castro🍓
### Curso=>2ºDAW A

1ºPaso: Crear un repositorio nuevo en github=> Como en prácticas anteriores, es imprescindible crear un repositorio nuevo. Dicho repositorio tendrá el nombre práctica-ldap. También, esta vez crearé directamente un readme.md de forma predeterminada.

![Creación del repositorio de GitHub](Capturas/1ºfoto.png)

2ºPrimeros pasos de la práctica(Crear el archivo VagrantFile y subir a GitHub)=> Tras crear el repositorio y clonarlo de forma local, se crea el archivo VagrantFile dentro de la carpeta generada. El contenido del VagrantFile será el siguiente:

![Creación del repositorio de GitHub](Capturas/2ºfoto.png)

Explicación y aclaración=> En este caso la práctica deja elegir realizar la provisión de cada máquina usando o bash o ansible. En mi caso,  he preferido usar ansible y por ello, el archivo VagrantFile tiene elementos de Ansible.
Vagrant.configure(“2”)=>Establece la estructura de configuración de Vagrant
cfg.vm.box=> Establece la imagen base de Debian que utilizarán la máquina virtual”debian/bookworm 64”.
cfg.ssh.insert_key=false: Evita que va gran sustituya la clave SSH predeterminada facilitando las conexiones de ansible en el entorno de desarrollo
vm.define=> permite definir cada una de las máquinas virtuales
vm.hostname=> establece el nombre de host de cada máquina
vm.network: private_network=>Configura una red privada con una dirección IP estática.
vm.provision :ansible=>Indica que se utilizarán sensible para el aprovisionamiento de la máquina virtual
ansible.playbook=> especifica el archivo PlayBook que se ejecutará después del arranque de la máquina virtual.

Como aprovisionamiento se establecerán los siguientes archivos: dns-playbook.yml”servidor dns”, negocio-playbook.yml”servidor web”, ldap-playbook.yml”servidor LDAP”.
Tras escribir el contenido de Vagrantfile, se sube a GitHub

![Creación del repositorio de GitHub](Capturas/3ºfoto.png)


