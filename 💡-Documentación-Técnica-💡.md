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

<h1> 📌 Microsoft Azure</h1>
<p>Azure es la plataforma de servicios en la nube de Microsoft. Ofrece servicios básicos de alojamiento en la nube como máquinas virtuales, servicios avanzados en la nube como el despliegue impulsado por el motor de Kubernetes, aprendizaje en máquina, servicios de bot impulsados por IA y más.

Lanzado por primera vez como Windows Azure a principios de 2010, Microsoft Azure es la respuesta directa de Microsoft al crecimiento de las plataformas AWS de Amazon y Cloud.</p>
<p>Mientras que Microsoft ofrece alojamiento regular basado en la nube, los principales puntos de venta de Azure son la plataforma de inteligencia artificial, los productos Blockchain y su estrecha colaboración con proveedores empresariales como SAP.</p>
<br>
<br>
<p>En cuanto a los servicios de infraestructura como servicio (IaaS) que Azure proporciona, estos son algunos de los más destacados:</p>
<ul>
<li>Máquinas virtuales: Azure te permite crear y gestionar máquinas virtuales para ejecutar tus aplicaciones y sistemas operativos en la nube. Puedes escalar verticalmente (más recursos en la misma máquina virtual) o horizontalmente (más máquinas virtuales) según tus necesidades.</li>
<li>Almacenamiento en la nube: Azure ofrece almacenamiento en la nube altamente escalable y duradero. Puedes almacenar y acceder a tus archivos, documentos y datos desde cualquier lugar del mundo. Además, hay diferentes tipos de almacenamiento disponibles según tus requerimientos, como almacenamiento de objetos, almacenamiento de archivos y almacenamiento de discos.</li>
<li>Redes virtuales: Azure te permite crear redes virtuales para conectar tus recursos en la nube de manera segura. Puedes configurar subredes, balanceadores de carga y gateways para tener una infraestructura de red flexible y escalable.</li>
<li>Copias de seguridad y recuperación ante desastres: Azure te permite realizar copias de seguridad de tus datos y sistemas en la nube, lo que garantiza la disponibilidad y protección de tus aplicaciones en caso de fallos o desastres.</li>
<li>Servicios de administración: Azure ofrece una serie de servicios de administración, como Azure Monitor, que te permiten supervisar y gestionar tus recursos en la nube de manera eficiente. También puedes automatizar tareas con Azure Automation y usar Azure Resource Manager para administrar y organizar tus recursos</li>
</ul>
<br>

![Servicios de Azure](https://www.abast.es/wp-content/uploads/2021/03/img_servicios_azure_2020_2.jpg)

<h2> Documentación de Azure </h2>
<p> Toda la documentación sobre los servicios que ofrece azure está en este <a href="https://learn.microsoft.com/es-es/azure/?product=popular">enlace</a>.</p>

<p> En él podemos encontrar diferentes servicios como:
<ul>
<li> <b>App Service</b>: Crea aplicaciones eficaces en la nube con rapidez para la web y móviles.</li>
<li> <b>Azure Cognitive Services</b>: Agrega funcionalidades de API inteligentes para habilitar interacciones contextuales.</li>
<li> <b>Azure Functions</b>: Procesa eventos con código sin servidor.</li>
<li> <b>Azure Kubernetes Service (AKS)</b>: Simpliifca la implementación, la gestión y las operaciones de Kubernetes.</li>
<li> <b>Azure OpenAI Service</b>: Aplica modelos de codificación y lenguaje avanzados a una variedad de casos de uso.</li>
<li> <b>Azure SQL</b>: Familia de SQL moderna para la migración y la modernización de aplicaciones.</li>
<li> <b>Azure Virtual Desktop</b>: La mejor experiencia de escritorio virtual que se ofrece en Azure.</li>
<li> <b>Azure Cosmos DB</b>: Base de datos NoSQL rápida con API abiertas para cualquier escala.</li>
<li> <b>Linux Virtual Machines</b>: Aprovisiona máquinas virtuales para Ubuntu, Red Hat, etc.</li>
<li> <b>Windows Virtual Machines</b>: Aprovisiona máquinas vituales Windows en cuestión de segundos.</li>
</ul>