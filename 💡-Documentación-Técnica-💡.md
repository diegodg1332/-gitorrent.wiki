## <h1>📌 Comandos básicos de Git:</h1>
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

## <h1>📌 Terraform</h1>
<p>Terraform es una herramienta de código abierto para la gestión de la<a href="#iac"> infraestructura como código (IaC)</a>. Con Terraform, los equipos de operaciones pueden definir, gestionar y automatizar la infraestructura de sus aplicaciones y servicios de manera programática. Terraform permite a los usuarios definir su infraestructura como código y luego desplegarla de manera consistente y repetible, reduciendo los errores y mejorando la eficiencia.
</p>

<p>Terraform es compatible con varios proveedores de nube y tecnologías de infraestructura, lo que permite a los equipos de operaciones utilizar una sola herramienta para gestionar su infraestructura en varios entornos y proveedores de nube. Terraform también ofrece un conjunto de comandos intuitivos para administrar la infraestructura, como crear, modificar y eliminar recursos de infraestructura. Además, Terraform tiene una sintaxis clara y fácil de leer, lo que facilita su uso incluso para aquellos que no tienen una gran experiencia en programación.
</p>

<p>
  Con Terraform, los equipos de operaciones pueden automatizar la creación y actualización de infraestructuras complejas y repetitivas. Esto les permite dedicar más tiempo a tareas de mayor valor, como la innovación y el desarrollo de nuevas características para sus aplicaciones y servicios.
</p>

<h2>Comandos básicos de Terraform</h2>
<p>Es una herramienta de codificación declarativa que permite a los desarrolladores utilizar un lenguaje de configuración denominado HCL (HashiCorp Configuration Language) para describir la nube de "estado final" deseada o la infraestructura local para ejecutar una aplicación.</p>
<p>_Comando init_</p>
<p>El comando terraform init se utiliza para inicializar una configuración de Terraform. Este es el primer comando que se debe ejecutar para cualquier configuración de Terraform nueva o existente.</p>

* terraform init [options] [SOURCE] [PATH]
<p>Opciones:</p>

* -backend=true - Inicializa el backend para este entorno.
* -backend-config=value - El valor puede ser una ruta a un archivo HCL o una cadena en el formato de ‘key = value’. Esto especifica la configuración adicional para combinar para el backend. Esto se puede especificar varias veces. Los indicadores especificados más adelante en la línea anulan los especificados anteriormente si entran en conflicto.
* -get=true - Descargue cualquier módulo para esta configuración.
* -input=true - Solicite información interactiva si es necesario. Si esto es falso y la entrada es init , init error.
* -lock=true - Bloquea el archivo de estado cuando se admite el bloqueo.
* -lock-timeout=0s - Duración de volver a intentar un bloqueo de estado.
* -no-color - Si se especifica, la salida no contendrá ningún color.
* -force-copy - Suprime las indicaciones sobre la copia de datos de estado. Esto es equivalente a proporcionar un “sí” a todos los mensajes de confirmación.

<p>_Comando output_</p>
<p>El comando terraform init se utiliza para inicializar una configuración de Terraform. Este es el primer comando que se debe ejecutar para cualquier configuración de Terraform nueva o existente.</p>

* terraform output [options] [name]

<p>Opciones:</p>

* -json - Si se especifica, las salidas se formatean como un objeto JSON, con una clave por salida. Si se especifica [name] , sólo se devolverá la salida especificada. Esto se puede canalizar en herramientas tales como jq para el procesamiento adicional.
* -state=path - Ruta al archivo de estado. El valor predeterminado es “terraform.tfstate”. Se ignora cuando se utiliza el estado remoto .
* -module=module_name - La ruta del módulo que ha -module=module_name salida. Por defecto es la ruta raíz. Otros módulos se pueden especificar mediante una lista separada por períodos. Ejemplo: “foo” haría referencia al módulo “foo” pero “foo.bar” haría referencia al módulo “bar” en el módulo “foo”.

<p>_Comando show_</p>
<p>El comando terraform show se utiliza para proporcionar una salida legible para humanos desde un archivo de estado o de plan.</p>

* terraform show [options] [path]

<p>Opciones:</p>

* -module-depth=n - Especifica la profundidad de los módulos a mostrar en la salida. De forma predeterminada, esto es -1, lo que ampliará todo.
* -no-color - Desactiva la salida con color.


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


<br>
<br>

<h2>Documentación de proveedores de Terraform</h2>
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


## <h1>📌 BASES DE DATOS</h1>

TABLESPACE: Una tablespace es un contenedor lógico que se utiliza para almacenar datos relacionados. Una tablespace es una unidad de almacenamiento lógico que se asigna a uno o más archivos físicos en el sistema operativo.

