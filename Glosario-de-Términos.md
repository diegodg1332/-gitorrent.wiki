Welcome to the -gitorrent wiki!
<h1>Comandos básicos de Git:</h1>
<ul>
<li>** git add .** hace seguimiento a todos los archivos del directorio.</li>
<li>** git push ** Mandar archivos de local a GitHub</li>
<li>   **git pull** Mandar archivos de GitHub a local</li>
<li> **git log** Ver los logs</li> 
<li> **git status** observar el estado</li>
<li> **git --help **(AYUDA)</li>
<li> **git init** Iniciar un repositorio</li>
<li> **git branch** mirar las ramas que tienes creadas</li>
<li> **git branch -m** Cambias el nombre a una rama</li>
<li> **git commit -m** "Nombre del commit" </li>
<li>** git commit --amend -m** "Nombre del commit": Si te equivocas y escribes mal el mensaje puedes usar(en el ultimo comit hecho)</li>
<li> **git checkout <Nombre de la rama>** moverse entre ramas</li>
<li> **git push --all** Pushea todas las ramas</li>
<li> **git push --set-upstream origin _<nombre> **Asocia una rama local con una rama remota existente</li>
</ul>

<h3><b>Alias para que el comando log muestre las ramas por colores y mas entendible</b></h3>
<p>git config --global alias.lg "log --graph --abbrev-commit --decorate --format=format:'%C(bold blue)%h%C(reset) - %C(bold green)(%ar)%C(reset) %C(white)%s%C(reset) %C(dim white)- %an%C(reset)%C(bold yellow)%d%C(reset)' --all" </p>
<br>
<h2>Estructura De Directorios Terraform</h2>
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
