# Welcome to the Prueba-E2E-en-la-ABP wiki!


## Entrega Semana 8

# Escenarios de Edición y Eliminación de Tags

| **ID**           | **Descripción**                                                                                             | **Funcionalidad**      | **Estrategia de Generación de Datos**                                | **Bug Reportado** |
|-------------------|-------------------------------------------------------------------------------------------------------------|-------------------------|------------------------------------------------------------------------|--------------------|
| EP_131       | Como administrador inicio sesión, publico una página y veo la url de la página con su titulo                                                                      | Crear Pages             | A priori a partir de un archivo json | N/A |
| EP_132       | Como administrador inicio sesión, creo una página con fecha de publicación anterior a la de hoy                                                                      | Crear Pages             | A priori a partir de un archivo json | La prueba falla [bug detectado](https://github.com/dfzapataUniAndes/Prueba-E2E-en-la-ABP/issues/21)|
| EP_133       | omo administrador inicio sesión, creo una página draft y la veo en el listado aplicando el filtro de drafts                                         | Listar Pages             | Pseudo aleatorio dinámico consumiendo api schema mockaroo | N/A |
| EP_134       | Como administrador inicio sesión, edito pagina con access member only y la veo en el listado de filtro de members only                                         | Listar Pages             | Pseudo aleatorio dinámico consumiendo api schema mockaroo para creación y actualización con apriori archivo json | N/A |
| EP_135       | Como administrador inicio sesión, creo y edito pagina con access paid-member only y la veo en el listado con filtro de paid-member only                                         | Listar Pages             | Crear con apriori archivo json y editar con Pseudo aleatorio dinámico consumiendo api schema mockaroo | N/A |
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



## Entrega Semana 7 

[Url entrega semana 7]()

En esta semana se avanzó en la implementación de escenarios de prueba E2E para la funcionalidades en Ghost utilizando Cypress. Se trabajó en la automatización de pruebas utilizando tres estrategias de generación de datos: Pool de datos a-priori, Pool de datos (pseudo) aleatorio dinámico y Escenario aleatorio

## Escenarios de prueba de pages
A continuación se describen los 30 escenarios de prueba que cubren diversas situaciones para la creación y edición de pages en Ghost:

ID | Descripción | Funcionalidad | Estrategia de Generación de Datos | Bug reportado
-- | -- | -- | -- | --
EP_01_A_PRIORI | Como administrador inicio sesión, creo una página en Ghost exitosamente y la veo en el listado de páginas | Crear Pages | Pool de datos a-priori, datos generados en un archivo json | N/A
EP_02_PSEUDO | Como administrador inicio sesión, creo una página en Ghost exitosamente y la veo en el listado de páginas | Crear Pages | Pool de datos (pseudo) aleatorio dinámico, datos generados consumiendo un api de mockaroo con esquema pages | N/A
EP_03_ALEATORIO | Como administrador inicio sesión, creo una página en Ghost exitosamente y la veo en el listado de páginas | Crear Pages | Escenario aleatorio, datos generados con faker y una semilla aleatoria | N/A
EP_04_A_PRIORI | Como administrador inicio sesión, creo una página con una imagen por defecto y la visualizo luego de creada | Crear Pages | Pool de datos a-priori, datos generados en un archivo json | N/A
EP_05_PSEUDO | Como administrador inicio sesión, creo una página con una imagen por defecto y la visualizo luego de creada | Crear Pages | Pool de datos (pseudo) aleatorio dinámico, datos generados consumiendo un api de mockaroo con esquema pages | N/A
EP_06_ALEATORIO | Como administrador inicio sesión, creo una página con una imagen por defecto y la visualizo luego de creada | Crear Pages | Escenario aleatorio, datos generados con faker y una semilla aleatoria | N/A
EP_07_A_PRIORI | Como administrador inicio sesión, creo una página como borrador y la visualizo en el listado de páginas como draft | Crear Pages | Pool de datos a-priori, datos generados en un archivo json | N/A
EP_08_PSEUDO | Como administrador inicio sesión, creo una página como borrador y la visualizo en el listado de páginas como draft | Crear Pages | Pool de datos (pseudo) aleatorio dinámico, datos generados consumiendo un api de mockaroo con esquema pages | N/A
EP_09_ALEATORIO | Como administrador inicio sesión, creo una página como borrador y la visualizo en el listado de páginas como draft | Crear Pages | Escenario aleatorio, datos generados con faker y una semilla aleatoria | N/A
EP_10_A_PRIORI | Como administrador inicio sesión, intento crear y hacer preview de una página en Ghost sin contenido y valido el draft generado | Crear Pages | Pool de datos a-priori, datos generados en un archivo json | N/A
EP_11_PSEUDO | Como administrador inicio sesión, intento crear y hacer preview de una página en Ghost sin contenido y valido el draft generado | Crear Pages | Pool de datos (pseudo) aleatorio dinámico, datos generados consumiendo un api de mockaroo con esquema pages | N/A
EP_12_ALEATORIO | Como administrador inicio sesión, intento crear y hacer preview de una página en Ghost sin contenido y valido el draft generado | Crear Pages | Escenario aleatorio, datos generados con faker y una semilla aleatoria | N/A
EP_13_A_PRIORI | Como administrador inicio sesión, edito el titulo de una página y la veo en el listado | Editar pages | Pool de datos a-priori, datos generados en un archivo json | N/A
EP_14_PSEUDO | Como administrador inicio sesión, edito el titulo de una página y la veo en el listado | Editar pages | Pool de datos (pseudo) aleatorio dinámico, datos generados consumiendo un api de mockaroo con esquema pages | N/A
EP_15_ALEATORIO | Como administrador inicio sesión, edito el titulo de una página y la veo en el listado | Editar pages | Escenario aleatorio, datos generados con faker y una semilla aleatoria | N/A
EP_16_A_PRIORI | Como administrador inicio sesión, creo una página con título que incluyen emoticones en Ghost exitosamente y la veo en el listado de páginas | Crear Pages | Pool de datos a-priori, datos generados en un archivo json | La prueba falla, se reporta el bug [Error al ingresar emóticones en el titulo de las pages](https://github.com/dfzapataUniAndes/Prueba-E2E-en-la-ABP/issues/8)
EP_17_ALEATORIO FRONTERA_SUPERIOR | Como administrador inicio sesión, creo una página con un titulo de 256 caracteres en Ghost y no se habilita la opción de Publish | Crear Pages | Escenario aleatorio, datos generados con faker y una semilla aleatoria | La prueba es exitosa ya que se habilita el botón de publicar, pero no sale ningún mensaje de advertencia, se reporta el bug [No se muestra mensaje de titulo no valido al crear pages](https://github.com/dfzapataUniAndes/Prueba-E2E-en-la-ABP/issues/12)
EP_18_ALEATORIO FRONTERA_INFERIOR | Como administrador inicio sesión, creo una página en Ghost con titulo de 254 caracteres, la veo en el listado de páginas y la elimino de manera exitosa | Crear Pages | Escenario aleatorio, datos generados con faker y una semilla aleatoria | La prueba es exitosa ya que se elimina la página, pero no aparece el titulo de manera correcta, se reporta el bug [Se muestra el titulo salido del modal de eliminación](https://github.com/dfzapataUniAndes/Prueba-E2E-en-la-ABP/issues/13)
EP_19_A_PRIORI | Como administrador inicio sesión, creo una página en Ghost, la veo en el listado de páginas y la elimino de manera exitosa | Crear Pages | Pool de datos a-priori, datos generados en un archivo json | N/A
EP_20_PSEUDO | Como administrador inicio sesión, creo una página en Ghost, la veo en el listado de páginas y la elimino de manera exitosa | Crear Pages | Pool de datos (pseudo) aleatorio dinámico, datos generados consumiendo un api de mockaroo con esquema pages | N/A
EP_21_A_PRIORI | Como administrador inicio sesión, creo una página con titulo de caracteres especiales en Ghost exitosamente y la veo en el listado de páginas | Crear Pages | Pool de datos a-priori, datos generados en un archivo json | N/A
EP_22_PSEUDO | Como administrador inicio sesión, creo una página con titulo de caracteres especiales en Ghost exitosamente y la veo en el listado de páginas | Crear Pages | Pool de datos (pseudo) aleatorio dinámico, datos generados consumiendo un api de mockaroo con esquema pages_naughty | La prueba puede fallar dependiendo los caracteres especiales que devuelva mockaroo, se reporta el bug [Error al ingresar caracteres especiales en el titulo de las pages](https://github.com/dfzapataUniAndes/Prueba-E2E-en-la-ABP/issues/14)ndes/Prueba-E2E-en-la-ABP/issues/14)
EP_23_ALEATORIO | Como administrador inicio sesión, creo una página con titulo de caracteres especiales en Ghost exitosamente y la veo en el listado de páginas | Crear Pages | Escenario aleatorio, datos generados con faker y una semilla aleatoria | La prueba falla, se reporta el bug [Error al ingresar caracteres especiales en el titulo de las pages](https://github.com/dfzapataUniAndes/Prueba-E2E-en-la-ABP/issues/14)ndes/Prueba-E2E-en-la-ABP/issues/14)
EP_24_A_PRIORI | Como administrador inicio sesión, creo una página, la público, luego reverso la publicación y la convierto en draft | Crear Pages | Pool de datos a-priori, datos generados en un archivo json | N/A
EP_25_PSEUDO | Como administrador inicio sesión, creo una página, la público, luego reverso la publicación y la convierto en draft | Crear Pages | Pool de datos (pseudo) aleatorio dinámico, datos generados consumiendo un api de mockaroo con esquema pages | N/A
EP_26_ALEATORIO | Como administrador inicio sesión, creo una página, la público, luego reverso la publicación y la convierto en draft | Crear Pages | Escenario aleatorio, datos generados con faker y una semilla aleatoria | N/A
EP_27_A_PRIORI | Como administrador inicio sesión, edito el titulo de una página, agrego una imagen y la veo en el listado | Editar Pages | Pool de datos a-priori, datos generados en un archivo json | N/A
EP_28_PSEUDO | Como administrador inicio sesión, edito el titulo de una página, agrego una imagen y la veo en el listado | Editar Pages | Pool de datos (pseudo) aleatorio dinámico, datos generados consumiendo un api de mockaroo con esquema pages | N/A
EP_29_ALEATORIO | Como administrador inicio sesión, edito el titulo de una página, agrego una imagen y la veo en el listado | Editar Pages | Escenario aleatorio, datos generados con faker y una semilla aleatoria | N/A
EP_30_ALEATORIO | Como administrador inicio sesión, edito el titulo de una página con 256 caracteres y se muestra el error Update failed | Editar Pages | Escenario aleatorio, datos generados con faker y una semilla aleatoria | N/A

## Escenarios de prueba de Post
A continuación se describen los 30 escenarios de prueba que cubren diversas situaciones para la creación de posts en Ghost:

| ID             | Descripción                                                                                                      | Funcionalidad   | Estrategia de Generación de Datos                                      | Bug reportado                                                                                         |
| -------------- | ---------------------------------------------------------------------------------------------------------------- | --------------- | ---------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| EP_31_A_PRIORI | Como administrador inicio sesión, creo un post en Ghost con titulo y contenido alfanumérico generados a priori desde archivo json. Luego lo veo en el listado de posts. | Crear Posts     | Pool de datos a-priori, datos generados en un archivo JSON             | N/A                                                                                                   |
| EP_32_PSEUDO   | Como administrador inicio sesión, creo un post en Ghost con titulo y contenido alfanumérico generados pseudo aleatoriamente. Luego lo veo en el listado de posts.           | Crear Posts     | Pool de datos pseudoaleatorio, datos generados con la biblioteca Faker.js y Faker-Schema| N/A                                                                                                   |
| EP_33_ALEATORIO| Como administrador inicio sesión, creo un post en Ghost con titulo y contenido alfanumérico generados aleatoriamente. Luego lo veo en el listado de posts.   | Crear Posts     | Escenario aleatorio, datos generados con Faker.js y semilla aleatoria                   | N/A                                                                                                   |
| EP_34_A_PRIORI | CComo administrador inicio sesión, creo un post en Ghost con titulo y contenido generados a priori desde archivo json con caracteres especiales. Luego lo veo en el listado de posts.                                           | Crear Posts     | Pool de datos a-priori, datos generados en un archivo JSON             | N/A                    |
| EP_35_PSEUDO   | Como administrador inicio sesión, creo un post en Ghost con titulo y contenido generados pseudo aleatoriamente con caracteres especiales. Luego lo veo en el listado de posts.                                           | Crear Posts     | Pool de datos pseudoaleatorio, datos generados con las biblioteca BLNS, Faker.js y Faker-Schema    | N/A                    |
| EP_36_ALEATORIO| Como administrador inicio sesión, creo un post en Ghost con titulo y contenido generados aleatoriamente con caracteres especiales. Luego lo veo en el listado de posts.                                          | Crear Posts     | Escenario aleatorio, datos generados con Faker.js, semilla aleatoria .        | N/A                                                                                                   |
| EP_37_A_PRIORI_FRONTERA_INFERIOR | Como administrador inicio sesión, trato de crear un post en Ghost sin titulo pero contenido alfanumérico creado a priori desde archivo json y hago clic en publicar. Luego veo el post en el listado de posts.                 | Crear Posts     | Pool de datos a-priori, datos generados en un archivo JSON             | N/A                                                                                                   |
| EP_38_PSEUDO_FRONTERA_INFERIOR  | Como administrador inicio sesión, trato de crear un post en Ghost sin titulo y contenido alfanumérico creado pesudo aleatorio y hago clic en publicar. Luego veo el post en el listado de posts.              | Crear Posts     |  Pool de datos pseudoaleatorio, datos generados con la biblioteca Faker.js y Faker-Schema       | N/A                                                                                                   |
| EP_39_ALEATORIO_FRONTERA_INFERIOR| Como administrador inicio sesión, trato de crear un post en Ghost sin titulo y contenido alfanumérico creado aleatoriamente y hago clic en publicar. Luego veo el post en el listado de posts.                 | Crear Posts     | Escenario aleatorio, datos generados con Faker.js y semilla aleatoria.                      | N/A                                                                                                   |
| EP_40_A_PRIORI_FRONTERA_SUPERIOR | Como administrador inicio sesión, trato de crear un post en Ghost con titulo que excede los 255 caracteres y contenido generado a priori y hago clic en publicar.          | Crear Posts     | Pool de datos a-priori, datos generados en un archivo JSON             | La prueba falla, se reporta el bug [Error cuando se ingresa un titulo muy largo en posts](https://github.com/dfzapataUniAndes/Prueba-E2E-en-la-ABP/issues/11)                                                                                                  |
| EP_41_PSEUDO_FRONTERA_SUPERIOR  | Como administrador inicio sesión, trato de crear un post en Ghost con titulo que excede los 255 caracteres y contenido generado de forma pseudo aletoria y hago clic en publicar.          | Crear Posts     |  Pool de datos pseudoaleatorio, datos generados con la biblioteca Faker.js y Faker-Schema| La prueba falla, se reporta el bug [Error cuando se ingresa un titulo muy largo en posts](https://github.com/dfzapataUniAndes/Prueba-E2E-en-la-ABP/issues/11)                                                                                                      |
| EP_42_ALETORIO_FRONTERA_SUPERIOR | Como administrador inicio sesión, trato de crear un post en Ghost con titulo que excede los 255 caracteres y contenido generado de forma aletoria y hago clic en publicar.   | Crear Posts     | Escenario aleatorio, datos generados con Faker.js y semilla aleatoria.                      | La prueba falla, se reporta el bug [Error cuando se ingresa un titulo muy largo en posts](https://github.com/dfzapataUniAndes/Prueba-E2E-en-la-ABP/issues/11)                                                                                                     |
| EP_43_A_PRIORI | Como administrador inicio sesión, creo un post en Ghost con titulo con caracteres especiales y contenido alfanumérico a priori desde archivo json. Luego lo veo en el listado de posts.                                        | Editar Posts    | Pool de datos a-priori, datos generados en un archivo JSON             | N/A                                                                                                   |
| EP_44_PSEUDO   | Como administrador inicio sesión, creo un post en Ghost con titulo con caracteres especiales y contenido alfanumérico  generados pseudo aleatoriamente. Luego lo veo en el listado de posts.                                       | Editar Posts    |  Pool de datos pseudoaleatorio, datos generados con la bibliotecas BLNs, Faker.js y Faker-Schema       | N/A                                                                                                   |
| EP_45_ALEATORIO| Como administrador inicio sesión, creo un post en Ghost con titulo con caracteres especiales y contenido alfanumérico generados aleatoriamente. Luego lo veo en el listado de posts.                                        | Editar Posts    | Escenario aleatorio, datos generados con Faker.js y semilla aleatoria.                      | N/A                                                                                                   |
| EP_46_A_PRIORI_FRONTERA_INFERIOR | Como administrador inicio sesión, trato de crear un post en Ghost sin titulo pero contenido con caracteres especiales creado a priori desde archivo json y hago clic en publicar. Luego lo veo en el listado de posts. | Crear Posts     | Pool de datos a-priori, datos generados en un archivo JSON             | N/A |
| EP_47_PSEUDO_FRONTERA_INFERIOR   | Como administrador inicio sesión, creo un post con título y contenido generados pseudoaleatoriamente con caracteres especiales.                        | Crear Posts     | Pool de datos pseudoaleatorio, datos generados con las biblioteca BLNS, Faker.js y Faker-Schema | N/A                                                                                                   |
| EP_48_ALEATORIO_FRONTERA_INFERIOR|Como administrador inicio sesión, trato de crear un post en Ghost sin titulo y contenido con caracteres especiales creado aleatoriamente y hago clic en publicar. Luego lo veo en el listado de posts.| Crear Posts     | Pool de datos pseudoaleatorio, datos generados con datos mínimos       |N/A                 |
| EP_49_A_PRIORI_FRONTERA_SUPERIOR | Como administrador inicio sesión, trato de crear un post en Ghost con titulo alfanumérico que excede los 255 caracteres y contenido (carateres especiales) generado a priori y hago clic en publicar. Luego lo veo en el listado de posts.       | Crear Posts     | Pool de datos a-priori, datos generados en un archivo JSON    | La prueba falla, se reporta el bug [Error cuando se ingresa un titulo muy largo en posts](https://github.com/dfzapataUniAndes/Prueba-E2E-en-la-ABP/issues/11)                                                                                                      |
| EP_50_PSEUDO_FRONTERA_SUPERIOR  | Como administrador inicio sesión, trato de crear un post en Ghost con titulo alfanumérico que excede los 255 caracteres y contenido (carateres especiales) generado de forma pseudo aletoria y hago clic en publicar. Luego lo veo en el listado de posts.                | Crear Posts     | Pool de datos pseudoaleatorio, datos generados con las biblioteca BLNS, Fkaer.js y Faker-Schema | La prueba falla, se reporta el bug [Error cuando se ingresa un titulo muy largo en posts](https://github.com/dfzapataUniAndes/Prueba-E2E-en-la-ABP/issues/11)                                                                                                      |
| EP_51_ALETORIO_FRONTERA_SUPERIOR| Como administrador inicio sesión, trato de crear un post en Ghost con titulo alfanumérico que excede los 255 caracteres y contenido  (carateres especiales) generado de forma aletoria y hago clic en publicar. Luego lo veo en el listado de posts.                                       | Crear Posts     | Pool de datos pseudoaleatorio, datos generados con datos mínimos       |La prueba falla, se reporta el bug [Error cuando se ingresa un titulo muy largo en posts](https://github.com/dfzapataUniAndes/Prueba-E2E-en-la-ABP/issues/11)   |
| EP_52_A_PRIORI | Como administrador inicio sesión, creo un post en Ghost con titulo alfanumérico generado a priori desde archivo json pero sin contenido. Luego lo veo en el listado de posts. Luego lo veo en el listado de posts.       | Crear Posts     | Escenario aleatorio, datos generados en un archivo JSON   | N/A                                                                                                   |
| EP_53_PSEUDO   | Como administrador inicio sesión, creo un post en Ghost con titulo alfanumérico generado pseudo aleatoriamente pero sin contenido. Luego lo veo en el listado de posts. Luego lo veo en el listado de posts.                                    | Crear Posts     | Pool de datos pseudoaleatorio, datos generados con datos mínimos       | N/A      |
| EP_54_ALEATORIO| Como administrador inicio sesión, creo un post en Ghost con titulo alfanumérico generado aleatoriamente pero sin contenido. Luego lo veo en el listado de posts. Luego lo veo en el listado de posts.       | Crear Posts     | Escenario aleatorio, datos generados con Faker.js, semilla aleatoria y caracteres especiales | N/A                                                                                                   |
| EP_55_A_PRIORI   | Como administrador inicio sesión, creo un post en Ghost con titulo con caracteres especiales, generado a priori desde archivo json, pero sin contenido. Luego lo veo en el listado de posts.                                      | Crear Posts     | Pool de datos a-priori, datos generados en un archivo JSON       | N/A       |
| EP_56_PSEUDO  | Como administrador inicio sesión, creo un post en Ghost con titulo con caracteres especiales, generado pseudo aleatoriamente, pero sin contenido. Luego lo veo en el listado de posts.      | Crear Posts     | Escenario aleatorio, datos generados con Faker.js, semilla aleatoria. y caracteres especiales | N/A                                                                                                   |
| EP_57_ALEATORIO   | Como administrador inicio sesión, creo un post en Ghost con titulo con caracteres especiales, generado aleatoriamente, pero sin contenido. Luego lo veo en el listado de posts.                                     | Crear Posts     | Pool de datos pseudoaleatorio, datos generados con datos mínimos       | N/A       |
| EP_58_A_PRIORI | Como administrador inicio sesión, creo un post en Ghost con titulo y contenido generados a priori desde archivo json con caracteres especiales y alfanuméricos mezclados. Luego lo veo en el listado de posts.       | Crear Posts     | Pool de datos a-priori, datos generados en un archivo JSON | N/A                                                                                                   |
| EP_59_PSEUDO   | Como administrador inicio sesión, creo un post en Ghost con título y contenido generados pseudo aleatoriamente mezclando caracteres especiales y alfanuméricos mezclados. Luego lo veo en el listado de posts.                                       | Crear Posts     | Pool de datos pseudoaleatorio, datos generados con datos mínimos       | N/A                 |
| EP_60_ALEATORIO| Como administrador inicio sesión, creo un post en Ghost con título y contenido generados completamente aleatorios mezclando caracteres especiales y alfanuméricos mezclados. Luego lo veo en el listado de posts.      | Crear Posts     | Escenario aleatorio, datos generados con Faker.js semilla aleatoria y caracteres especiales con BLNs | N/A                                                                                                   |

## Escenarios de prueba de Members

ID | Descripción | Funcionalidad | Estrategia de Generación de Datos | Bug reportado
-- | ----- | -- | -- | --
EP_61_A_PRIORI | Como administrador de Ghost, creo un nuevo Member con el campo de Email | Crear Member | Pool de datos a-priori, datos generados en un archivo json | N/A
EP_62_PSEUDO | Como administrador de Ghost, creo un nuevo Member con el campo de Email | Crear Member | Pseudo-aleatorio | N/A
EP_63_ALEATORIO | Como administrador de Ghost, creo un nuevo Member con el campo de Email | Crear Member | Aleatorio | N/A
EP_64_A_PRIORI | Como administrador de Ghost, creo un nuevo Member con el campo de Email y Name | Crear Member | Pool de datos a-priori, datos generados en un archivo json | N/A
EP_65_PSEUDO | Como administrador de Ghost, creo un nuevo Member con el campo de Email y Name | Crear Member | Pseudo-aleatorio | N/A
EP_66_ALEATORIO | Como administrador de Ghost, creo un nuevo Member con el campo de Email y Name | Crear Member | Aleatorio | N/A
EP_67_A_PRIORI | Como administrador de Ghost, creo un nuevo Member con el campo de Email, Name y Labels | Crear Member | Pool de datos a-priori, datos generados en un archivo json | N/A
EP_68_PSEUDO | Como administrador de Ghost, creo un nuevo Member con el campo de Email, Name y Labels | Crear Member | Pseudo-aleatorio | N/A
EP_69_ALEATORIO | Como administrador de Ghost, creo un nuevo Member con el campo de Email, Name y Labels | Crear Member | Aleatorio | N/A
EP_70_A_PRIORI | Como administrador de Ghost, creo un nuevo Member con el campo de Email, Name, Labels y Note | Crear Member | Pool de datos a-priori, datos generados en un archivo json | N/A
EP_71_PSEUDO | Como administrador de Ghost, creo un nuevo Member con el campo de Email, Name, Labels y Note | Crear Member | Pseudo-aleatorio | N/A
EP_72_ALEATORIO | Como administrador de Ghost, creo un nuevo Member con el campo de Email, Name, Labels y Note | Crear Member | Aleatorio | N/A
EP_73_FRONTERA_SUPERIOR_A_PRIORI | Como administrador de Ghost, al crear un nuevo Member con el campo de Name con más de 191 caracteres debe aparecer el error "Name cannot be longer than 191 characters." | Crear Member | Pool de datos a-priori, datos generados en un archivo json | N/A
EP_74_FRONTERA_SUPERIOR_A_PRIORI | Como administrador de Ghost, al crear un nuevo Member con el campo de Email con más de 65 caracteres debe aparecer el error de "Invalid Email". | Crear Member | Pool de datos a-priori, datos generados en un archivo json | N/A
EP_75_FRONTERA_SUPERIOR_A_PRIORI | Como administrador de Ghost, al crear un nuevo Member con un Label con más de 191 caracteres debe aparecer el error de "Validation failed for label". | Crear Member | Pool de datos a-priori, datos generados en un archivo json | N/A
EP_76_FRONTERA_SUPERIOR_A_PRIORI | Como administrador de Ghost, al crear un nuevo Member con el campo de notas con más de 500 caracteres debe aparecer el error de "Note is too long." | Crear Member | Pool de datos a-priori, datos generados en un archivo json | N/A
EP_77_FRONTERA_SUPERIOR_PSEUDO | Como administrador de Ghost, al crear un nuevo Member con el campo de Name con más de 191 caracteres debe aparecer el error "Name cannot be longer than 191 characters." | Crear Member | Pseudo-aleatorio | N/A
EP_78_FRONTERA_SUPERIOR_PSEUDO | Como administrador de Ghost, al crear un nuevo Member con el campo de Email con más de 191 caracteres debe aparecer el error de "Invalid Email". | Crear Member | Pseudo-aleatorio | https://github.com/dfzapataUniAndes/Prueba-E2E-en-la-ABP/issues/16
EP_79_FRONTERA_SUPERIOR_PSEUDO | Como administrador de Ghost, al crear un nuevo Member con un Label con más de 191 caracteres debe aparecer el error de "Validation failed for label". | Crear Member | Pseudo-aleatorio | https://github.com/dfzapataUniAndes/Prueba-E2E-en-la-ABP/issues/17
EP_80_FRONTERA_SUPERIOR_PSEUDO | Como administrador de Ghost, al crear un nuevo Member con el campo de notas con más de 500 caracteres debe aparecer el error de "Note is too long." | Crear Member | Pseudo-aleatorio | N/A
EP_81_FRONTERA_SUPERIOR_ALEATORIO | Como administrador de Ghost, al crear un nuevo Member con el campo de Name con más de 191 caracteres debe aparecer el error "Name cannot be longer than 191 characters." | Crear Member | Aleatorio | https://github.com/dfzapataUniAndes/Prueba-E2E-en-la-ABP/issues/18
EP_82_FRONTERA_SUPERIOR_ALEATORIO | Como administrador de Ghost, al crear un nuevo Member con el campo de Email con más de 65 caracteres debe aparecer el error de "Invalid Email". | Crear Member | Aleatorio | N/A
EP_83_FRONTERA_SUPERIOR_ALEATORIO | Como administrador de Ghost, al crear un nuevo Member con un Label con más de 191 caracteres debe aparecer el error de "Validation failed for label". | Crear Member | Aleatorio | N/A
EP_84_FRONTERA_SUPERIOR_ALEATORIO | Como administrador de Ghost, al crear un nuevo Member con el campo de notas con más de 500 caracteres debe aparecer el error de "Note is too long." | Crear Member | Aleatorio | N/A
EP_85_A_PRIORI | Como administrador de Ghost, al crear un nuevo Member con caracteres especiales en el campo de Email debe aparecer el error "Invalid Email". | Crear Member | Pool de datos a-priori, datos generados en un archivo json | N/A
EP_86_PSEUDO | Como administrador de Ghost, al crear un nuevo Member con caracteres especiales en el campo de Email debe aparecer el error "Invalid Email". | Crear Member | Pseudo-aleatorio | N/A
EP_87_ALEATORIO | Como administrador de Ghost, al crear un nuevo Member con caracteres especiales en el campo de Email debe aparecer el error "Invalid Email". | Crear Member | Aleatorio | N/A
EP_88_PSEUDO | Como administrador de Ghost, al crear un nuevo Member con el campo de Name con más de 100 caracteres el botón de Save y el formulario deben ser visibles | Crear Member | Pseudo-aleatorio | N/A
EP_89_PSEUDO | Como administrador de Ghost, al crear un miembro en Ghost sin email y hago clic en guardar aparece el error "Please enter an email". | Crear Member | Pseudo-aleatorio | N/A
EP_90_ALEATORIO | Como administrador de Ghost, al crear un miembro en Ghost sin email y hago clic en guardar aparece el error "Please enter an email". | Crear Member | Aleatorio | N/A



## Escenarios de prueba de Tags
A continuación se describen los 30 escenarios de prueba que cubren diversas situaciones para la creación de tags en Ghost:</p>

| **ID**           | **Descripción**                                                                                             | **Funcionalidad** | **Estrategia de Generación de Datos**                                | **Bug reportado** |
|-------------------|-------------------------------------------------------------------------------------------------------------|-------------------|------------------------------------------------------------------------|--------------------|
| EP_90_A_PRIORI    | Como administrador inicio sesión, creo un tag con título y descripción válidos y lo veo en el listado        | Crear Tags        | Pool de datos a-priori, datos generados en un archivo JSON            | N/A                |
| EP_91_A_PRIORI    | Como administrador inicio sesión, creo un tag sin descripción y lo veo en el listado                        | Crear Tags        | Pool de datos a-priori, datos generados en un archivo JSON            | N/A                |
| EP_92_A_PRIORI    | Como administrador inicio sesión, intento crear un tag sin título pero con descripción y valido el error    | Crear Tags        | Pool de datos a-priori, datos generados en un archivo JSON            | N/A                |
| EP_93_A_PRIORI    | Como administrador inicio sesión, intento crear un tag con un título muy largo y valido el error            | Crear Tags        | Pool de datos a-priori, datos generados en un archivo JSON            | N/A                |
| EP_94_A_PRIORI    | Como administrador inicio sesión, creo un tag con caracteres especiales en la descripción y lo veo listado  | Crear Tags        | Pool de datos a-priori, datos generados en un archivo JSON            |       N/A|
| EP_95_A_PRIORI    | Como administrador inicio sesión, creo un tag con emojis en la descripción y lo veo listado                 | Crear Tags        | Pool de datos a-priori, datos generados en un archivo JSON            | N/A                |
| EP_96_A_PRIORI    | Como administrador inicio sesión, intento crear un tag con título vacío y caracteres especiales en descripción | Crear Tags        | Pool de datos a-priori, datos generados en un archivo JSON            | N/A                |
| EP_97_A_PRIORI    | Como administrador inicio sesión, creo un tag con comillas en la descripción y lo veo listado               | Crear Tags        | Pool de datos a-priori, datos generados en un archivo JSON            | N/A                |
| EP_98_A_PRIORI    | Como administrador inicio sesión, creo un tag con descripción vacía y título normal                        | Crear Tags        | Pool de datos a-priori, datos generados en un archivo JSON            | N/A                |
| EP_99_A_PRIORI    | Como administrador inicio sesión, creo un tag válido con título y descripción regulares y lo veo listado    | Crear Tags        | Pool de datos a-priori, datos generados en un archivo JSON            | N/A                |
| EP_100_PSEUDO     | Como administrador inicio sesión, creo un tag con título corto y descripción breve                          | Crear Tags        | Pool de datos pseudoaleatorio, generado con faker-schema              | N/A                |
| EP_101_PSEUDO     | Como administrador inicio sesión, creo un tag con título normal y descripción normal                        | Crear Tags        | Pool de datos pseudoaleatorio, generado con faker-schema              | N/A                |
| EP_102_PSEUDO     | Como administrador inicio sesión, creo un tag con título largo y descripción corta                          | Crear Tags        | Pool de datos pseudoaleatorio, generado con faker-schema              | [Al ingresar un titulo muy largo en el titulo de las tags no se activa el botón de guardar] (https://github.com/dfzapataUniAndes/Prueba-E2E-en-la-ABP/issues/9)                 |
| EP_103_PSEUDO     | Como administrador inicio sesión, creo un tag con título corto y descripción larga                          | Crear Tags        | Pool de datos pseudoaleatorio, generado con faker-schema              | N/A                |
| EP_104_PSEUDO     | Como administrador inicio sesión, intento crear un tag con título vacío y descripción pseudoaleatoria       | Crear Tags        | Pool de datos pseudoaleatorio, generado con faker-schema              | N/A                |
| EP_105_PSEUDO     | Como administrador inicio sesión, creo un tag con título pseudoaleatorio y descripción vacía               | Crear Tags        | Pool de datos pseudoaleatorio, generado con faker-schema              | N/A                |
| EP_106_PSEUDO     | Como administrador inicio sesión, creo un tag con caracteres especiales en el título                       | Crear Tags        | Pool de datos pseudoaleatorio, generado con faker-schema              | [Al ingresar un titulo muy largo en el titulo con caracteres especiales y trata de dirigir a la pagina del tag creado no la encuentra] (https://github.com/dfzapataUniAndes/Prueba-E2E-en-la-ABP/issues/10)               |
| EP_107_PSEUDO     | Como administrador inicio sesión, creo un tag con caracteres especiales en la descripción                  | Crear Tags        | Pool de datos pseudoaleatorio, generado con faker-schema              | N/A                |
| EP_108_PSEUDO     | Como administrador inicio sesión, creo un tag con emojis en el título                                      | Crear Tags        | Pool de datos pseudoaleatorio, generado con faker-schema              | N/A                |
| EP_109_PSEUDO     | Como administrador inicio sesión, creo un tag con emojis en la descripción                                 | Crear Tags        | Pool de datos pseudoaleatorio, generado con faker-schema              | N/A                |
| EP_110_ALEATORIO  | Como administrador inicio sesión, creo un tag con título y descripción aleatorios                         | Crear Tags        | Escenario aleatorio, datos generados con faker y semilla aleatoria    | N/A                |
| EP_111_ALEATORIO  | Como administrador inicio sesión, creo un tag aleatorio sin descripción                                  | Crear Tags        | Escenario aleatorio, datos generados con faker y semilla aleatoria    | N/A                |
| EP_112_ALEATORIO  | Como administrador inicio sesión, intento crear un tag aleatorio sin título                              | Crear Tags        | Escenario aleatorio, datos generados con faker y semilla aleatoria    | N/A                |
| EP_113_ALEATORIO  | Como administrador inicio sesión, creo un tag con caracteres especiales en el título                     | Crear Tags        | Escenario aleatorio, datos generados con faker y semilla aleatoria    | N/A                |
| EP_114_ALEATORIO  | Como administrador inicio sesión, creo un tag con caracteres especiales en la descripción                | Crear Tags        | Escenario aleatorio, datos generados con faker y semilla aleatoria    | N/A                |
| EP_115_ALEATORIO  | Como administrador inicio sesión, creo un tag con emojis en el título                                    | Crear Tags        | Escenario aleatorio, datos generados con faker y semilla aleatoria    | N/A                |
| EP_116_ALEATORIO  | Como administrador inicio sesión, creo un tag con emojis en la descripción                               | Crear Tags        | Escenario aleatorio, datos generados con faker y semilla aleatoria    | N/A                |
| EP_117_ALEATORIO  | Como administrador inicio sesión, intento crear un tag con título muy largo                              | Crear Tags        | Escenario aleatorio, datos generados con faker y semilla aleatoria    | N/A                |
| EP_118_ALEATORIO  | Como administrador inicio sesión, intento crear un tag con descripción muy larga                         | Crear Tags        | Escenario aleatorio, datos generados con faker y semilla aleatoria    | N/A                |
| EP_119_ALEATORIO  | Como administrador inicio sesión, creo un tag válido con título y descripción regulares                  | Crear Tags        | Escenario aleatorio, datos generados con faker y semilla aleatoria    | N/A                |
| EP_120_ALEATORIO  | Como administrador inicio sesión, intento crear un tag con título largo y descripción vacía              | Crear Tags        | Escenario aleatorio, datos generados con faker y semilla aleatoria    | N/A                |

## Estrategias Utilizadas

### 1. **Pool de datos a-priori**
- Se utilizan archivos `tags.json`, `pages.json`, `pages.json`, `pages_naughty.json`, `members-a-priori.json` con entradas predefinidas que cubren diversos casos válidos e inválidos, como:
  - Títulos vacíos.
  - Descripciones vacías.
  - Títulos o descripciones con caracteres especiales.
  - Emojis.
  - Límites de longitud (títulos y descripciones extremadamente largos).
- Estos datos permiten validar comportamientos esperados en situaciones controladas y reproducibles.

### 2. **Pool de datos (pseudo) aleatorio dinámico**
- Se generan entradas pseudoaleatorias utilizando la librería `faker-schema`.
- El esquema incluye combinaciones únicas de:
  - Títulos y descripciones normales.
  - Casos con caracteres especiales.
  - Títulos largos o cortos.
  - Descripciones largas o vacías.
- Esto permite explorar comportamientos dinámicos manteniendo una estructura predefinida.
- También se hizo uso de schemes de `mockaroo` los cuales se consumen por el api en cada ejecución de los escenarios

### 3. **Escenarios aleatorios con Faker.js**
- Utilizando `Faker.js` con una semilla aleatoria, se generan entradas completamente aleatorias.
- Estos datos validan la capacidad de Ghost para manejar:
  - Datos no estándar.
  - Combinaciones impredecibles de longitud y contenido.
- Incluyen títulos y descripciones con valores como emojis, caracteres especiales, y longitudes variables.

## Resumen de la Implementación

### **Cobertura de Escenarios**
- Se implementaron múltiples casos de prueba que verifican el manejo de entradas válidas e inválidas durante funcionalidades de pages, tags, posts y members en Ghost.
- Los escenarios prueban:
  - Casos a-priori predefinidos para comportamientos esperados.
  - Entradas pseudoaleatorias para variabilidad controlada.
  - Datos completamente aleatorios para escenarios impredecibles.

### **Validaciones Incluidas**
- Verificar que los recursos se creen correctamente con entradas válidas.
- Asegurar que se muestren errores al intentar crear recursos con entradas inválidas (p. ej., títulos vacíos, descripciones muy largas).
- Validar que los recursos creados se visualicen correctamente en el listado.

### **Estructura del Código**
- Las pruebas están organizadas en una estructura **Given, When, Then**:
  - **Given**: Configura el entorno inicial (p. ej., iniciar sesión, navegar a la página de recursos).
  - **When**: Realiza las acciones necesarias (p. ej., crear un recurso, completar el formulario).
  - **Then**: Verifica el resultado esperado (p. ej., validar el error o la creación exitosa del recurso).
- Esto facilita el mantenimiento, la reutilización de pasos, y asegura la claridad en las pruebas.

## Defectos por manejo de datos inválidos

Se encontraron 11 defectos en la ejecución de las pruebas 
[Registro de incidencias](https://github.com/dfzapataUniAndes/Prueba-E2E-en-la-ABP/issues)

![image](https://github.com/user-attachments/assets/24433e94-2a94-4c87-899a-8cb2ff6d22ff)

## Listado de funcionalidades probadas

### Crear Pages 
Desde la vista principal de pages existe la opción de crear una nueva Página, la cual lleva a una nueva vista en la cual se puede agregar una imagen introductoria, un título, y un texto para el contenido.  A la derecha de esta vista se puede desplegar un menú con las siguientes configuraciones: URL del post, fecha de publicación, Tags, Acceso al post, Síntesis del contenido, Autores del post, Destacar este post, Historia del Post, Inyección de código, Google meta data, X Card, Facebook card, Atajos del teclado. 

### Editar Pages 
Desde la vista de Pages al hacer clic en una página, se pueden ver los detalles del post ya creado y así editar los diferentes detalles o configuraciones previamente creados. 

### Crear Member
El administrador de ghost puede crear miembros del sitio web para que puedan subscribirse y recibir anuncios de los posts que se crean, indicando un Name, email, labels, note, además de suscribirlo a newsletters. 

### Crear Post
Desde la vista de Posts se encuentra el botón de Crear nuevo Post, el cual muestra una nueva vista en donde se puede agregar una imagen principal para cada post, un Título, y el texto del contenido. A la derecha de esta vista se puede desplegar un menú con las siguientes configuraciones: URL del post, fecha de publicación, Tags, Acceso al post, Síntesis del contenido, Autores del post, Destacar este post, Historia del Post, Inyección de código, Google meta data, X Card, Facebook card, Atajos del teclado. 

### Crear Tag
Desde la vista principal de Tags existe la opción de crear un nuevo tag, la cual lleva a una nueva vista en la cual se puede agregar datos cómo Nombre, Color, imagen del tag, slug, descripción, y unas opciones de contenido extra para optimización de motores de búsqueda como Meta data, X card, Facebook Card, Inyección de código. 

## Entrega Semana 6 
[Url entrega semana 6](https://github.com/dfzapataUniAndes/Prueba-E2E-en-la-ABP/wiki/Entrega-semana-6)