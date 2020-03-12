## Gestión de la Historias de Usuario:
### Creación de las tareas
* Crear issues con nombre _HUXX-NombreDeLaTarea_ donde _XX_ es el número de la historia de usuario correspondiente.
* Asignar etiqueta de la pareja.
### Desarrollo de las tareas
* Pasar las tareas por las distintas etapas hasta cerrarlas.
* Actualizar HU y sus escenarios correspondientes en la rama **develop**.
  * Hay que ser **específico**.
  * Poner todos los **datos** que sean **relevantes**.
  * En el caso de ser una HU de visualización de diagrama **acompañar con imagen** de como debería de verse.
### Gestión del Product Backlog
* Estimar las fechas de finalización de las HU en el Product Backlog. 
* Durante el desarrollo de la HU actualizar su estado a **EN CURSO** en el [Product Backlog](https://docs.google.com/spreadsheets/d/1-mP7vgruDpIj8CKCvBVDqFyz_7dwrxKCtpqvso2JObE/edit#gid=0).
* Cuando se hayan completado todas las tareas de la HU , cambiar su estado a **TESTING** para que otra pareja compruebe que la HU se ha satisfecho correctamente.
* Si esta no encuentras problemas, se cambiará el estado de la HU a **TERMINADA**.
## Gestión del código
### Branching
* Ramas principales: master y develop.
* Solo se mergeará **develop a master** al acabar el sprint.
* Por cada tarea crear una subrama **a partir de develop** con nombre _feature/HUXX_nombre_tarea_ donde _XX_ es el número de la HU correspondiente.
* Una vez cerrada la tarea se mergeará la subrama **a develop**.
### Commits
* Siempre hacer **commit and push** de la subrama cuando se hayan hecho cambios relevantes y sin errores en el código.
* Los commits tienen que seguir la estructura _#numeroIssue descripción_.
### Recomendaciones
* Cada vez que se implemente código testeable hacer sus tests lo antes posible.
* No seguir implementando tareas sin haber realizado los tests correspondientes.