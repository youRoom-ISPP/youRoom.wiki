- [Política de ramas](https://github.com/youRoom-ISPP/youRoom2/wiki/Casos-de-uso)
- [Política de commits](https://github.com/youRoom-ISPP/youRoom2/wiki/Pol%C3%ADtica-de-ramas-y-commit)
- [Apertura de pull requests]()
- [Identificación y notificación de incidencias]()

## Política de ramas

Para la política de ramas, se aplicará la metodología propuesta desde la asignatura de ISSP. Se debe seguir rigurosamente el flujo del siguiente esquema.

![gitflow golden](https://cdn.discordapp.com/attachments/814177582496219220/821715917318258718/unknown.png)

La persona que desarrolle, debe hacerlo sobre su **rama local de la tarea** en cuestión. Esta rama se crea desde la **copia local** de la rama **develop**.

Las personas encargadas de una tarea deben crear un issue en el Project del repositorio (en el caso de que no esté creado), añadiendo un nombre identificador de la tarea, así como el resto de atributos propios de un issue. Esta tarjeta debe estar en la columna "To Do" mientras no se inicie.

**Una tarea debe tener el siguiente formato**: CU-Nombre de tarea (donde CU serían las siglas del caso de uso asociado que implementa). En caso de que la tarea no pertenezca a un caso de uso, se debe ignorar el encabezado de siglas y poner directamente el nombre de la tarea.

A continuación, se asigna la tarea a las personas responsables se crea la rama. Es importante respetar en todo momento el diagrama indicado arriba. La rama debe crearse en local, a partir de la **copia local de la develop**, por lo que es esencial que esté **correctamente actualizada con los últimos cambios**.

**Una rama debe tener el siguiente formato**: CU-#ID (donde CU serían las siglas del caso de uso asociado que implementa e ID el número identificador de la tarea que se indica en Project).

Las siglas de los casos de uso asociados (CU) vienen definidas en el documento [Casos de uso](https://github.com/youRoom-ISPP/youRoom/wiki/Casos-de-uso).
En caso de tener que realizar tareas no relacionadas con los casos de uso, la tarea tendrá simplemente su nombre y la rama el nombre de la tarea más su identificador.

## Política de commits

Para la realización de commit se incluirá un título descriptivo de la tarea, seguido de un guion, # y el identificador de la tarea

**Un commit debe tener el siguiente formato**: Título descriptivo de tarea-#ID (donde ID es el número identificador de la tarea que se indica en Project).

Por ejemplo, para la tarea asociada al caso de uso Realizar publicación(RP), la tarea creada sería: 

        RP: Implementar formulario

Para la creación de una rama asociada a esta tarea, la rama tendría un formato estilo:
        
        RP-#1 

Para la realización de un commit, este debe incluir un título y una descripción que hagan referencia a la tarea que se está tratando:
 
        Título descriptivo-#1
        
        Aquí se podría dar mayor detalle, tras la línea en blanco que debe separar el título del cuerpo...

## Apertura de pull request (PR)

Una vez finalizada una tarea, lista para ser integrada en la rama develop, la persona responsable de la actividad tendrá que abrir un PR que proponga integrar en la rama develop la rama de la tarea.

Se recuerda que es imprescindible cumplimentar toda la información del PR (incluidos los datos de la columna derecha, tales como revisores, milestone, project...).

Todo PR debe tener asignado como mínimo a 2 revisores, siendo al menos uno de ellos un coordinador del proyecto.

El PR será aceptado para merge con al menos la aprobación formal de uno de los revisores (debe aprobarla mediante revisión desde Github), siendo posible una aprobación verbal del resto. Todos los revisores están obligados a pronunciarse antes de que pueda darse por aceptado el PR.

## Identificación y creación de incidencias

Durante el desarrollo del trabajo pueden surgir incidencias en cuanto al código se refiere ya sea por errores no encontrados previamente o por la ausencia de una parte de una funcionalidad, por ejemplo. De cara a solucionar estos "issues" se establece la siguiente política respecto al manejo de las incidencias.

En primer lugar, todas las incidencias tienen que aparecer en el tablero del proyecto a modo de tarea, la cual tendrá una **etiqueta** denominada "incidencia" sumada a las de "frontend" y "backend", según convenga. También se ha de asignar un milestone y el proyecto, de indicar el encargado de realizarla se encargarán los coordinadores. Además, la tarea debe ser titulada como se estableció en apartados anteriores: con el caso de uso al que pertenezca (si lo tiene) y un título representativo de la misma. En cuanto a la descripción, esta debe contener una **breve presentación** del hecho y en qué **rama** se ha dado, los **pasos** que hay que realizar para que se manifieste el error y alguna **orientación** de cara a su resolución.

Estas tareas se resolverán en **ramas creadas a partir de aquella en la que se identificó el error**; es decir, si probando el código de la rama develop (para una muestra en clase, por ejemplo) se da alguna incidencia, la rama debe provenir de la develop. Para el nombrado de estas ramas se ha de **seguir la política de ramas** explicada en líneas anteriores, como si de una tarea normal se tratase.

La **pull request** relacionada a la incidencia, una vez se haya solucionado, se realizará sobre su rama de partida y, en su descripción, debe incluir la **explicación del procedimiento de resolución**. Para lo demás, seguirá las directrices que se comentan en el apartado específico de las PR.