## Gestión de la Historias de Usuario:
### Creación de las tareas para la HU
* Crear issues en el proyecto correspondiente al sprint con nombre _HUXX-NombreDeLaTarea_ donde _XX_ es el número de la historia de usuario correspondiente.
* Asignar etiqueta de la pareja.
### Desarrollo de la tareas
* Pasar las tareas por las distintas etapas hasta cerrarlas.
* Actualizar HU correspondiente en la rama **develop**.
  * Hay que ser **específico**.
  * Poner todos los **datos** que sean **relevantes**.
  * En el caso de ser una HU de visualización de diagrama **acompañar con imagen** de como debería de verse.
### Gestión del Product Backlog
* Durante el desarrollo de la HU actualizar su estado en el [Product Backlog](https://docs.google.com/spreadsheets/d/1-mP7vgruDpIj8CKCvBVDqFyz_7dwrxKCtpqvso2JObE/edit#gid=0).
* Cuando se haya completado la HU cambiar su estado a **TESTING** para que otra pareja compruebe que todo funciona correctamente.
* Si esta no encuentras errores, se cambiará el estado de la HU a **TERMINADA**.
## Gestión del código
### Branching
* Ramas principales: master y develop.
* Solo se mergeará **develop a master** al acabar el sprint.
* Por cada tarea crear una subrama **a partir de develop** con nombre _feature/numeroIssue_nombreTarea_.
* Una vez terminada y revisada la tarea, si no hay errores se mergeará la subrama **a develop**.
### Commits
* Siempre hacer **commit and push** de la subrama cuando se hayan hecho cambios relevantes y sin errores en el código.
* Los commits tienen que seguir la estructura _#numeroIssue descripción_.