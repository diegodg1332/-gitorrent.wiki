Welcome to the -gitorrent wiki!
<h1>Comandos básicos de Git:</h1>
<ul>
<li> <p>git add .</p> hace seguimiento a todos los archivos del directorio.</li>
<li> <p>git push</p>  Mandar archivos de local a GitHub</li>
<li> <p>git pull</p> Mandar archivos de GitHub a local</li>
<li><p> git log</p> Ver los logs</li> 
<li><p> git status</p> observar el estado</li>
<li><p> git --help</p>(AYUDA)</li>
<li> <p>git init</p> Iniciar un repositorio</li>
<li><p> git branch</p> mirar las ramas que tienes creadas</li>
<li><p> git branch -m</p> Cambias el nombre a una rama</li>
<li><p> git commit -m</p> "Nombre del commit" </li>
<li><p> git commit --amend -m "Nombre del commit"</p> Si te equivocas y escribes mal el mensaje puedes usar(en el ultimo commit hecho)</li>
<li><p> git checkout <Nombre de la rama> </p> moverse entre ramas</li>
<li><p> git push --all </p> Pushea todas las ramas</li>
<li><p> git push --set-upstream origin _<nombre> </p> Asocia una rama local con una rama remota existente</li>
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
