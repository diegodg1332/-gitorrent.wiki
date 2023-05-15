<h1>📌 Comandos básicos de Git:</h1>
<ul>
<li> <b>git add .</b> hace seguimiento a todos los archivos del directorio.</li>
<li> <b>git push</b>  Mandar archivos de local a GitHub</li>
<li> <b>git pull</b> Mandar archivos de GitHub a local</li>
<li><b> git log</b> Ver los logs</li> 
<li><b> git status</b> observar el estado</li>
<li><b> git --help</b>(AYUDA)</li>
<li> <b>git init</b> Iniciar un repositorio</li>
<li><b> git branch</b> mirar las ramas que tienes creadas</li>
<li><b> git branch -m</b> Cambias el nombre a una rama</li>
<li><b> git commit -m</b> "Nombre del commit" </li>
<li><b> git commit --amend -m "Nombre del commit"</b> Si te equivocas y escribes mal el mensaje puedes usar(en el ultimo commit hecho)</li>
<li><b> git checkout <Nombre de la rama> </b> moverse entre ramas</li>
<li><b> git checkout -- . </b> reconstruye el proyecto a como estaba en el último commit</li>
<li><b> git push --all </b> Pushea todas las ramas</li>
<li><b> git push --set-upstream origin _<nombre> </b> Asocia una rama local con una rama remota existente</li>
<li><b> git fetch </b> descarga los últimos cambios de un repositorio remoto a una rama local, sin fusionar los cambios con la rama actual</li>
<li><b> git merge </b> combina los cambios de dos o más ramas de un repositorio, fusionando el código en una sola rama</li>
<li><b> git rebase </b> permite cambiar la base de una rama a otra, reescribiendo la historia del proyecto de forma más lineal, es decir, los cambios de una rama se aplican directamente sobre otra rama, en lugar de crear una nueva fusión.</li>
</ul>

<h3><b>Alias para que el comando log muestre las ramas por colores y más entendible</b></h3>
<p>git config --global alias.lg "log --graph --abbrev-commit --decorate --format=format:'%C(bold blue)%h%C(reset) - %C(bold green)(%ar)%C(reset) %C(white)%s%C(reset) %C(dim white)- %an%C(reset)%C(bold yellow)%d%C(reset)' --all" </p>


<br>
<h1>📌 Estructura De Directorios Terraform</h1>
<br>
<ul>
<li>.terraform: Este directorio contiene los archivos de estado local de Terraform y se crea automáticamente cuando se ejecuta terraform init.</li>
<li>main.tf: Este archivo contiene la definición de los recursos de infraestructura que se crean en un proveedor en particular (por ejemplo, AWS, Azure, etc.).</li>
<li>variables.tf: Este archivo define todas las variables de entrada que se usan en el archivo main.tf.</li>
<li>terraform.tfstate: Este archivo contiene el estado actual de la infraestructura creada por Terraform.</li>
<li>terraform.tfstate.backup: Este archivo es una copia de seguridad del archivo terraform.tfstate.</li>
<li>provider.tf: Este archivo define la configuración del proveedor de infraestructura (por ejemplo, AWS, Azure, etc.) que se utiliza.</li>
<li>modules/: Este directorio contiene los módulos de Terraform utilizados para crear los recursos de infraestructura en main.tf. Cada módulo tiene su propia estructura de archivos.</li>
<li> DMZ - zona de red montada entre internet y la red interna </li>
<li> CDN - software como servicio que esta en la nube </li>
<li> </li>
</ul>

<img width="377" alt="estructura_directorios_terraform" src="https://user-images.githubusercontent.com/131359837/236130744-aac773d7-fa94-405e-973f-ad739ccb68ef.png">


<br>
<br>

<h1>📌 Documentación de proveedores de Terraform</h1>
<p><a href="https://registry.terraform.io/namespaces/hashicorp">Visitar HashiCorp en Terraform Registry</a></p>
<ul>
  <li>Amazon Web Services (AWS)</li>
  <li>Microsoft Azure</li>
  <li>Google Cloud Platform (GCP)</li>
  <li>Oracle Cloud Infrastructure (OCI)</li>
  <li>VMware vSphere</li>
  <li>DigitalOcean</li>
  <li>Linode</li>
  <li>OpenStack</li>
</ul>


# 📌 BASES DE DATOS

TABLESPACE: Una tablespace es un contenedor lógico que se utiliza para almacenar datos relacionados. Una tablespace es una unidad de almacenamiento lógico que se asigna a uno o más archivos físicos en el sistema operativo.

