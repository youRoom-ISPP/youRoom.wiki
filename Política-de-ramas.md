Para la política de ramas, se aplicará la metodología propuesta desde la asignatura de ISSP. Se debe seguir rigurosamente el flujo del siguiente esquema.

![gitflow golden](https://cdn.discordapp.com/attachments/814177582496219220/821715917318258718/unknown.png)

La persona que desarrolle, debe hacerlo sobre su **rama local de la tarea** en cuestión. Esta rama se crea desde la **copia local** de la rama **develop**.

Las personas encargadas de una tarea deben crear un issue en el Project del repositorio (en el caso de que no esté creado), añadiendo un nombre identificador de la tarea, así como el resto de atributos propios de un issue. Esta tarjeta debe estar en la columna "To Do" mientras no se inicie.

**Una tarea debe tener el siguiente formato**: CU-Nombre de tarea (donde CU serían las siglas del caso de uso asociado que implementa). En caso de que la tarea no pertenezca a un caso de uso, se debe ignorar el encabezado de siglas y poner directamente el nombre de la tarea.

A continuación, se asigna la tarea a las personas responsables se crea la rama. Es importante respetar en todo momento el diagrama indicado arriba. La rama debe crearse en local, a partir de la **copia local de la develop**, por lo que es esencial que esté **correctamente actualizada con los últimos cambios**.

**Una rama debe tener el siguiente formato**: CU-#ID (donde CU serían las siglas del caso de uso asociado que implementa e ID el número identificador de la tarea que se indica en Project).

Las siglas de los casos de uso asociados (CU) vienen definidas en el documento [Casos de uso](https://github.com/youRoom-ISPP/youRoom/wiki/Casos-de-uso).
En caso de tener que realizar tareas no relacionadas con los casos de uso, la tarea tendrá simplemente su nombre y la rama el nombre de la tarea más su identificador.

[Volver a la política de repositorio](https://github.com/youRoom-ISPP/youRoom/wiki/Pol%C3%ADtica-de-repositorio)