Welcome to the -gitorrent wiki!

*** * Comandos basicos de Git:**
* git add . <br>
* git commit -m "comentario"
* git push
* git pull
* git log

<h3><b>git push --all</b></h3>
<p>Pushea todas las ramas</p> 

<h3><b>Comando para que el log muestre las ramas por colores</b></h3>
<p>git config --global alias.lg "log --graph --abbrev-commit --decorate --format=format:'%C(bold blue)%h%C(reset) - %C(bold green)(%ar)%C(reset) %C(white)%s%C(reset) %C(dim white)- %an%C(reset)%C(bold yellow)%d%C(reset)' --all" </p>

<h3> git push --set-upstream origin _<nombre>_
<p>Asocia una rama local con una rama remota existente</p>