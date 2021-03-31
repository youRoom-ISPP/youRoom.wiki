Para el producto software en desarrollo se han identificado los siguientes casos de uso.


| ID  | Descripción |
| ------------- | ------------- |
| CU-001   | El usuario **debe poder** loguearse en el sistema.   |
| CU-002   | El usuario **debe poder** consultar las publicaciones destacadas por otros usuarios.   |
| CU-003   | El usuario **debe poder** consultar las publicaciones según una categoría seleccionada.   |
| CU-004   | El usuario **debe poder** publicar una fotografía, añadirle descripción y las categorías a las que pertenece. Asimismo, debe poder confirmar que quiere realizar una publicación.   |
| CU-005   | El usuario **debe poder** añadir un enlace a la publicación. |
| CU-006   | El usuario **debe poder** destacar desde su perfil una publicación.  |
| CU-007   | El usuario **debe poder** valorar una publicación.   |
| CU-008   | El usuario **debe poder** consultar las posiciones de otros usuarios en el ranking.  |
| CU-009   | El usuario **debe poder** visualizar su perfil, donde podrá ver sus publicaciones.  |



A su vez se establecen los siguientes requisitos de información.


| ID  | Entidad| Descripción |
| ------------- | ------------- | ------------- |
| RI-001   | UsuarioPerfil  | **Debe tener los atributos**: nombre usuario, email, contraseña y descripción. 
| RI-002   | UsuarioPerfil  | **Puede tener**: un contador de vida, cero o muchas publicaciones, cero o muchas puntuaciones y ser o no ser premium. 
| RI-003   | Publicación| **Debe tener los atributos**:  imagen, fecha de publicación, descripción, categorías, totalValoraciones y usuario propietario. 
| RI-004   | Publicación| **Puede tener**: ser o no ser destacada, cero o muchos enlaces y cero o muchas puntuaciones. 
| RI-005   | Etiqueta| **Debe tener los atributos**: nombre, enlace, porcentajeX, porcentajeY y publicación. 
| RI-006   | Valoración| **Debe tener los atributos**: usuario realizador, publicación puntuada y la puntuación debe ser un entero de 1...5. 
| RI-007   | Destacada | **Debe tener los atributos**: si está o no destacada, la fecha en al que fue destacada y que publicación se destaca. 
| RI-008   | Premium | **Debe tener los atributos**: usuario premium y fecha en la que realizó las suscripción. 
| RI-009   | ContadorVida | **Debe tener los atributos**: usuario al que le pertenece el contador, número de vidas compradas, número de vidas semanales y si está activado. 



Con todo esto se definen las siguientes reglas de negocio.


| ID  | Caso de uso| Descripción |
| ------------- | ------------- | ------------- |
| RN-001   | CU-004 | El **usuario fremium** no podrá publicar si no tiene vidas. 
| RN-002   | CU-004 | El **usuario fremium** gasta una vida al publicar 
| RN-003   | CU-004 | El **usuario premium** puede publicar de forma ilimitada. 
| RN-004   | CU-006 | Los **usuarios fremium** tienen un límite de 2 etiquetas por publicación. 
| RN-005   | CU-006 | Los **usuarios premium** no tienen un límite de enlaces por publicación. 
| RN-006   | CU-007 | Los **usuarios fremium** no podrán destacar una publicación si no tienen vidas. 
| RN-007   | CU-007 | El **usuario fremium** consumirá 2 vidas para poder destacar una publicación. 
| RN-008   | CU-008 | El **usuario premium** debe gastar el 10% de sus valoraciones para poder destacar, teniendo que ser 50 puntos como mínimo. 
| RN-009   | CU-008 | La **valoración** será el sumatorio de las puntuaciones de los usuarios a una publicación. 
| RN-010   | CU-008 | El **usuario** podrá puntuar una publicación y actualizarlo. 
| RN-011   | CU-006 | Las **publicaciones** solo estarán **destacadas** durante un día. 

Como resultado, se obtiene el siguiente UML de clases.

![classDiagram](https://user-images.githubusercontent.com/49660205/113135923-05939200-9223-11eb-9b00-b868e2a8be1d.png)

