Welcome to the -gitorrent wiki!

*** * Comandos basicos de Git:**
* git add . <br>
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

<h3><b>git push --all</b></h3>



<p>Pushea todas las ramas</p> 

<h3><b>Comando para que el log muestre las ramas por colores</b></h3>
<p>git config --global alias.lg "log --graph --abbrev-commit --decorate --format=format:'%C(bold blue)%h%C(reset) - %C(bold green)(%ar)%C(reset) %C(white)%s%C(reset) %C(dim white)- %an%C(reset)%C(bold yellow)%d%C(reset)' --all" </p>

<h3> git push --set-upstream origin _<nombre>_
<p>Asocia una rama local con una rama remota existente</p>

<h2>*Vocabulario*</h2>

DataSource- conecta una servidor de aplicación con una base de datos 

Backend - Es donde se ejecuta el código 

Clusterizacion - Replica la configuración de los servidor es decir una asociación de servidores 