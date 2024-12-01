# Welcome to the Prueba-E2E-en-la-ABP wiki!


## Entrega Semana 8

### Estrategia de pruebas
La estrategia de pruebas está en el siguiente [archivo](https://uniandes-my.sharepoint.com/:w:/g/personal/js_rodriguezm12345_uniandes_edu_co/EeBoIiUYd01GkWbEmn8NyUcB_e3GTbYLn_eqnD5j3uaCAg?e=M8oQ4L) 

### Inventarios de pruebas manuales

Las pruebas exploratorias se definieron en el siguiente archivo de [pruebas exploratorias](https://uniandes-my.sharepoint.com/:x:/g/personal/de_escobarc1_uniandes_edu_co/EbQA6mmoS_lAjfdZGhWmKPEBjk0kY-77y1F7CqU7kKsVvg?e=YGp0Li)

### Registro de incidencias
Se encontraron 20 bugs con la etiqueta bug entrega final
https://github.com/dfzapataUniAndes/Prueba-E2E-en-la-ABP/issues 

### Vídeo 
Enlace vídeo entrega finalizada

https://youtu.be/ZFeDNJeWd_w?si=tdmMDLedeFE9wwwL


### Escenarios automatizados de la estrategia de pruebas para la primera semana 
Estas se ejecutan de acuerdo al readme del repo

| **ID**           | **Descripción**                                                                                             | **Funcionalidad**      | **Estrategia de Generación de Datos**                                | **Bug Reportado** |
|-------------------|-------------------------------------------------------------------------------------------------------------|-------------------------|------------------------------------------------------------------------|--------------------|
EP_121 | Como administrador de Ghost, puedo editar el Email de un Member existente | Editar Member | Aleatorio | [Bug](https://github.com/dfzapataUniAndes/Prueba-E2E-en-la-ABP/issues/19)
EP_122 | Como administrador de Ghost, puedo editar el Email y el Nombre de un Member existente | Editar Member | Aleatorio | N/A
EP_123 | Como administrador de Ghost, puedo editar el Email, y las notas de un Member existente | Editar Member | A-Pseudo | N/A
EP_124 | Como administrador de Ghost, al editar un Member existente no puedo agregar más de 191 caracteres en el campo de Name | Editar Member | Aleatorio | [bug](https://github.com/dfzapataUniAndes/Prueba-E2E-en-la-ABP/issues/22)
EP_125 | Como administrador de Ghost, al editar un Member existente no puedo agregar más de 190 caracteres en el campo de Email | Editar Member | A-Priori | [bug](https://github.com/dfzapataUniAndes/Prueba-E2E-en-la-ABP/issues/23)
EP_126 | Como administrador de Ghost, al editar un Member existente agregando emojis en el campo de Email debe generar error | Editar Member | A-Priori | N/A
EP_127 | Como administrador de Ghost, al editar un Member existente agregando más de 60 caracteres en el campo de Name, puedo guardar los cambios correctamente | Editar Member | A-Priori | N/A
EP_128 | Como administrador de Ghost, al editar un Member existente no debe ser posible agregar caracteres especiales en el email y en el nombre, y debe mostrar un error al guardar | Editar Member | Aleatorio | N/A
EP_129 | Como administrador de Ghost, después de haber creado 10 Members puedo eliminar cualquiera aleatoriamente | Eliminar Member | Aleatorio | N/A
EP_130 | Como administrador de Ghost, al editar un member existente con un nombre de más de 60 caracteres puedo eliminar correctamente el Member | Eliminar Member | Aleatorio | N/A
| EP_131       | Como administrador inicio sesión, publico una página y veo la url de la página con su titulo                                                                      | Crear Pages             | A priori a partir de un archivo json | N/A |
| EP_132       | Como administrador inicio sesión, creo una página con fecha de publicación anterior a la de hoy                                                                      | Crear Pages             | A priori a partir de un archivo json | La prueba falla [bug detectado](https://github.com/dfzapataUniAndes/Prueba-E2E-en-la-ABP/issues/21)|
| EP_133       | omo administrador inicio sesión, creo una página draft y la veo en el listado aplicando el filtro de drafts                                         | Listar Pages             | Pseudo aleatorio dinámico consumiendo api schema mockaroo | N/A |
| EP_134       | Como administrador inicio sesión, edito pagina con access member only y la veo en el listado de filtro de members only                                         | Listar Pages             | Pseudo aleatorio dinámico consumiendo api schema mockaroo para creación y actualización con apriori archivo json | N/A |
| EP_135  | Como administrador inicio sesión, creo y edito pagina con access paid-member only y la veo en el listado con filtro de paid-member only  | Listar Pages  | Crear con apriori archivo json y editar con Pseudo aleatorio dinámico consumiendo api schema mockaroo | N/A |
| EP_136       | Como administrador inicio sesión, edito pagina, quito authors y sale error de validación                                         | Editar Pages             | Crear con apriori archivo json y editar con Pseudo aleatorio dinámico consumiendo api schema mockaroo  | Se detecta [bug](https://github.com/dfzapataUniAndes/Prueba-E2E-en-la-ABP/issues/24) de refresco en el mensaje de error|
| EP_137       | Como administrador inicio sesión, edito una página deshabilitando el titulo y veo que no se muestra el titulo al ver la url de la página | Deshabilitar titulo pages | Crear con apriori archivo json y editar con Pseudo aleatorio dinámico consumiendo api schema mockaroo | N/A |
| EP_138       |  Como administrador inicio sesión, creo una página con schedule en 10 minutos, y se observa en el listado con filtro de scheduled | Listar Pages             | A priori a partir de un archivo json | N/A |
| EP_139       |  Como administrador inicio sesión, creo una página con schedule, revierto el schedule y la veo en el listado con filtro de draft | Revertir schedule pages  | Escenario aleatorio, datos generados con faker y una semilla aleatoria | N/A |
| EP_140       |  Como administrador inicio sesión, creo y edito una página, me devuelvo a un estado anterior y veo el titulo inicial | Revertir estado anterior pages  | Escenario aleatorio, datos generados con faker y una semilla aleatoria | N/A |
| EP_151_EDIT       | Editar un tag cambiando solo el título                                                                      | Editar Tags             | Título original y nuevo generados manualmente                         | N/A                |
| EP_152_EDIT       | Editar un tag cambiando solo la descripción                                                                | Editar Tags             | Descripción original y nueva generadas manualmente                    | N/A                |
| EP_153_EDIT       | Editar un tag cambiando título y descripción                                                              | Editar Tags             | Título y descripción generados manualmente                            | N/A                |
| EP_154_EDIT       | Editar un tag agregando caracteres especiales al título                                                   | Editar Tags             | Generación de datos manual con caracteres especiales                  | N/A                |
| EP_155_EDIT       | Editar un tag agregando emojis al título                                                                  | Editar Tags             | Generación de datos manual con emojis                                 | N/A                |
| EP_156_EDIT       | Editar un tag cambiando la descripción a una muy larga                                                    | Editar Tags             | Generación de datos con `faker` para crear descripciones extensas      | N/A                |
| EP_157_EDIT       | Editar un tag cambiando la descripción a vacía                                                            | Editar Tags             | Descripción vacía generada manualmente                                | N/A                |
| EP_158_EDIT       | Editar un tag dejando el título vacío (debe fallar)                                                       | Editar Tags             | Título vacío generado manualmente                                     | N/A                |
| EP_159_DELETE     | Eliminar un tag desde el detalle                                                                          | Eliminar Tags           | Datos generados manualmente con título y descripción válidos          | N/A                |
| EP_160_DELETE     | Verificar mensaje exacto antes de eliminar un tag                                                        | Eliminar Tags           | Datos generados manualmente para validar mensaje del modal            | N/A                |
| EP_160_DELETE     | Verificar mensaje exacto antes de eliminar un tag                                                        | Eliminar Tags           | Datos generados manualmente para validar mensaje del modal            | N/A                |
| EP_161    | Debe permitir seleccionar la fecha correcta al programar un post                                                      | Programar Post           | Datos generados manualmente para validar            | N/A                |
| EP_162    | Como administrador edito una imagen recortándola, aplico efectos y guardo los cambios correctamente                                                     | Programar Post           | Datos generados manualmente para validar            | N/A                |
| EP_163    | Como administrador visualizo y restauro ediciones previas de un post                                                     | Programar Post           | Datos generados manualmente para validar            | N/A                |
| EP_164    | Como administrador inicio sesión, creo un post en Ghost con titulo y contenido generados aleatoriamente excesivamente largo. Luego lo veo en el listado de posts                                                     | Crear Post           | Datos generados de forma aleatoria          | N/A                |
| EP_165    | Como administrador inicio sesión, creo un post en Ghost con titulo y contenido generados aleatoriamente excesivamente largo. Luego lo veo en el listado de posts   | Crear Post           | Datos generados de forma aleatoria          | N/A                |
| EP_166    | Como administrador inicio sesión, creo un post en Ghost con titulo y contenido generados pseudo aleatoriamente con caracteres especiales. Luego lo veo en el listado de posts   | Crear Post           | Datos generados de forma pseudo aleatoria          | N/A                |
| EP_167    | Como administrador inicio sesión, creo un post en Ghost con titulo y contenido generados aleatoriamente con caracteres especiales. Luego lo veo en el listado de posts.   | Crear Post           | Datos generados de forma aleatoria          | N/A                |
| EP_168    | Como administrador inicio sesión, trato de crear un post en Ghost sin titulo pero contenido alfanumérico creado a priori desde archivo json y hago clic en publicar. Luego veo el post en el listado de posts.   | Crear Post           | Datos generados desde pool de datos         | N/A                |
| EP_169    | Como administrador inicio sesión, trato de crear un post en Ghost sin titulo y contenido alfanumérico creado pesudo aleatorio y hago clic en publicar. Luego veo el post en el listado de posts.   | Crear Post           |  Datos generados de forma pesudo aleatoria    | N/A                |
| EP_170    | Como administrador inicio sesión, trato de crear un post en Ghost sin titulo y contenido alfanumérico creado pesudo aleatorio y hago clic en publicar. Luego veo el post en el listado de posts.      | Crear Post           | Datos generados de forma pesudo aleatoria | N/A                |


## Entrega Semana 7 

[Url entrega semana 7](https://github.com/dfzapataUniAndes/Prueba-E2E-en-la-ABP/wiki/%23%23-Entrega-Semana-7)



## Entrega Semana 6 
[Url entrega semana 6](https://github.com/dfzapataUniAndes/Prueba-E2E-en-la-ABP/wiki/Entrega-semana-6)