Welcome to the -gitorrent wiki!
<h1>Comandos básicos de Git:</h1>
* git add . hace seguimiento a todos los archivos del directorio.
* git push: Mandar archivos de local a GitHub
* git pull: Mandar archivos de GitHub a local
* git log: Ver los logs 
* git status: observar el estado
* git --help: (AYUDA)
* git init: Iniciar un repositorio
* git branch: mirar las ramas que tienes creadas
* git branch -m: Cambias el nombre a una rama
* git commit -m "Nombre del commit" 
* git commit --amend -m "Nombre del commit": Si te equivocas y escribes mal el mensaje puedes usar(en el ultimo comit hecho)
* git checkout <Nombre de la rama>: moverse entre ramas
* git push --all <p>Pushea todas las ramas</p> 

<h3><b>Alias para que el comando log muestre las ramas por colores y mas entendible</b></h3>
<p>git config --global alias.lg "log --graph --abbrev-commit --decorate --format=format:'%C(bold blue)%h%C(reset) - %C(bold green)(%ar)%C(reset) %C(white)%s%C(reset) %C(dim white)- %an%C(reset)%C(bold yellow)%d%C(reset)' --all" </p>

* git push --set-upstream origin _<nombre> Asocia una rama local con una rama remota existente


<h1>ESTRUCTURA DE DIRECTORIOS TERRAFORM</h1>
* .terraform: Este directorio contiene los archivos de estado local de Terraform y se crea automáticamente cuando se ejecuta terraform init.
* main.tf: Este archivo contiene la definición de los recursos de infraestructura que se crean en un proveedor en particular (por ejemplo, AWS, Azure, etc.).
* variables.tf: Este archivo define todas las variables de entrada que se usan en el archivo main.tf.
* outputs.tf: Este archivo define las salidas de los recursos de infraestructura que se crean en el archivo main.tf.
* terraform.tfstate: Este archivo contiene el estado actual de la infraestructura creada por Terraform.
* terraform.tfstate.backup: Este archivo es una copia de seguridad del archivo terraform.tfstate.
* provider.tf: Este archivo define la configuración del proveedor de infraestructura (por ejemplo, AWS, Azure, etc.) que se utiliza.
* modules/: Este directorio contiene los módulos de Terraform utilizados para crear los recursos de infraestructura en main.tf. Cada módulo tiene su propia estructura de archivos.