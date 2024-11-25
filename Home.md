# Welcome to the Prueba-E2E-en-la-ABP wiki!

## Entrega Semana 7 

[Url entrega semana 7]()

En esta semana se avanzó en la implementación de escenarios de prueba E2E para la funcionalidades en Ghost utilizando Cypress. Se trabajó en la automatización de pruebas utilizando tres estrategias de generación de datos: Pool de datos a-priori, Pool de datos (pseudo) aleatorio dinámico y Escenario aleatorio

## Listado de funcionalidades 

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

## Estrategias usadas en los escenarios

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

<!--StartFragment--><h4><strong>Escenarios de prueba de Post</strong></h4><p>A continuación se describen los 30 escenarios de prueba que cubren diversas situaciones para la creación de posts en Ghost:</p>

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

<!--StartFragment--><h4><strong>Escenarios de prueba de Tag</strong></h4><p>A continuación se describen los 30 escenarios de prueba que cubren diversas situaciones para la creación de tags en Ghost:</p>

## Escenarios de Prueba: Crear Tags

| **ID**           | **Descripción**                                                                                             | **Funcionalidad** | **Estrategia de Generación de Datos**                                | **Bug reportado** |
|-------------------|-------------------------------------------------------------------------------------------------------------|-------------------|------------------------------------------------------------------------|--------------------|
| EP_90_A_PRIORI    | Como administrador inicio sesión, creo un tag con título y descripción válidos y lo veo en el listado        | Crear Tags        | Pool de datos a-priori, datos generados en un archivo JSON            | N/A                |
| EP_91_A_PRIORI    | Como administrador inicio sesión, creo un tag sin descripción y lo veo en el listado                        | Crear Tags        | Pool de datos a-priori, datos generados en un archivo JSON            | N/A                |
| EP_92_A_PRIORI    | Como administrador inicio sesión, intento crear un tag sin título pero con descripción y valido el error    | Crear Tags        | Pool de datos a-priori, datos generados en un archivo JSON            | N/A                |
| EP_93_A_PRIORI    | Como administrador inicio sesión, intento crear un tag con un título muy largo y valido el error            | Crear Tags        | Pool de datos a-priori, datos generados en un archivo JSON            | N/A                |
| EP_94_A_PRIORI    | Como administrador inicio sesión, creo un tag con caracteres especiales en la descripción y lo veo listado  | Crear Tags        | Pool de datos a-priori, datos generados en un archivo JSON            | N/A                |
| EP_95_A_PRIORI    | Como administrador inicio sesión, creo un tag con emojis en la descripción y lo veo listado                 | Crear Tags        | Pool de datos a-priori, datos generados en un archivo JSON            | N/A                |
| EP_96_A_PRIORI    | Como administrador inicio sesión, intento crear un tag con título vacío y caracteres especiales en descripción | Crear Tags        | Pool de datos a-priori, datos generados en un archivo JSON            | N/A                |
| EP_97_A_PRIORI    | Como administrador inicio sesión, creo un tag con comillas en la descripción y lo veo listado               | Crear Tags        | Pool de datos a-priori, datos generados en un archivo JSON            | N/A                |
| EP_98_A_PRIORI    | Como administrador inicio sesión, creo un tag con descripción vacía y título normal                        | Crear Tags        | Pool de datos a-priori, datos generados en un archivo JSON            | N/A                |
| EP_99_A_PRIORI    | Como administrador inicio sesión, creo un tag válido con título y descripción regulares y lo veo listado    | Crear Tags        | Pool de datos a-priori, datos generados en un archivo JSON            | N/A                |
| EP_100_PSEUDO     | Como administrador inicio sesión, creo un tag con título corto y descripción breve                          | Crear Tags        | Pool de datos pseudoaleatorio, generado con faker-schema              | N/A                |
| EP_101_PSEUDO     | Como administrador inicio sesión, creo un tag con título normal y descripción normal                        | Crear Tags        | Pool de datos pseudoaleatorio, generado con faker-schema              | N/A                |
| EP_102_PSEUDO     | Como administrador inicio sesión, creo un tag con título largo y descripción corta                          | Crear Tags        | Pool de datos pseudoaleatorio, generado con faker-schema              | N/A                |
| EP_103_PSEUDO     | Como administrador inicio sesión, creo un tag con título corto y descripción larga                          | Crear Tags        | Pool de datos pseudoaleatorio, generado con faker-schema              | N/A                |
| EP_104_PSEUDO     | Como administrador inicio sesión, intento crear un tag con título vacío y descripción pseudoaleatoria       | Crear Tags        | Pool de datos pseudoaleatorio, generado con faker-schema              | N/A                |
| EP_105_PSEUDO     | Como administrador inicio sesión, creo un tag con título pseudoaleatorio y descripción vacía               | Crear Tags        | Pool de datos pseudoaleatorio, generado con faker-schema              | N/A                |
| EP_106_PSEUDO     | Como administrador inicio sesión, creo un tag con caracteres especiales en el título                       | Crear Tags        | Pool de datos pseudoaleatorio, generado con faker-schema              | N/A                |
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
- Se utiliza un archivo `tags.json` con entradas predefinidas que cubren diversos casos válidos e inválidos, como:
  - Títulos vacíos.
  - Descripciones vacías.
  - Títulos o descripciones con caracteres especiales.
  - Emojis.
  - Límites de longitud (títulos y descripciones extremadamente largos).
- Estos datos permiten validar comportamientos esperados en situaciones controladas y reproducibles.

### 2. **Datos dinámicos con Faker.js**
- Se generan 10 entradas pseudoaleatorias utilizando la librería `faker-schema`.
- El esquema incluye combinaciones únicas de:
  - Títulos y descripciones normales.
  - Casos con caracteres especiales.
  - Títulos largos o cortos.
  - Descripciones largas o vacías.
- Esto permite explorar comportamientos dinámicos manteniendo una estructura predefinida.

### 3. **Escenarios aleatorios con Faker.js**
- Utilizando `Faker.js` con una semilla aleatoria, se generan 10 entradas completamente aleatorias.
- Estos datos validan la capacidad de Ghost para manejar:
  - Datos no estándar.
  - Combinaciones impredecibles de longitud y contenido.
- Incluyen títulos y descripciones con valores como emojis, caracteres especiales, y longitudes variables.


## Resumen de la Implementación

### **Cobertura de Escenarios**
- Se implementaron múltiples casos de prueba que verifican el manejo de entradas válidas e inválidas durante la creación de tags en Ghost.
- Los escenarios prueban:
  - Casos a-priori predefinidos para comportamientos esperados.
  - Entradas pseudoaleatorias para variabilidad controlada.
  - Datos completamente aleatorios para escenarios impredecibles.

### **Validaciones Incluidas**
- Verificar que los tags se creen correctamente con entradas válidas.
- Asegurar que se muestren errores al intentar crear tags con entradas inválidas (p. ej., títulos vacíos, descripciones muy largas).
- Validar que los tags creados se visualicen correctamente en el listado.

### **Estructura del Código**
- Las pruebas están organizadas en una estructura **Given, When, Then**:
  - **Given**: Configura el entorno inicial (p. ej., iniciar sesión, navegar a la página de tags).
  - **When**: Realiza las acciones necesarias (p. ej., crear un tag, completar el formulario).
  - **Then**: Verifica el resultado esperado (p. ej., validar el error o la creación exitosa del tag).
- Esto facilita el mantenimiento, la reutilización de pasos, y asegura la claridad en las pruebas.



## Entrega Semana 6 
[Url entrega semana 6](https://github.com/dfzapataUniAndes/Prueba-E2E-en-la-ABP/wiki/Entrega-semana-6)


## Listado de funcionalidades 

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

## Escenarios seleccionados para pruebas

ID | Descripción | Funcionalidad
-- | -- | -- 
EP_01 | Como administrador inicio sesión, creo una página en Ghost exitosamente y la veo en el listado de páginas | Crear Pages 
EP_02 | Como administrador inicio sesión, creo una página con una imagen por defecto y la visualizo luego de creada | Crear Pages 
EP_03 | Como administrador inicio sesión, creo una página como borrador y la visualizo en el listado de páginas como draft | Crear Pages 
EP_04 | Como administrador inicio sesión, intento crear y hacer preview de una página en Ghost sin contenido y valido el draft generado | Crear Pages 
EP_05 | Como administrador inicio sesión, creo un post en Ghost exitosamente y lo veo en el listado de posts | Crear Posts 
EP_06 | Como administrador inicio sesión, trato de crear un post en Ghost sin completar el titulo, el contenido y hago clic en publicar| Crear Posts 
EP_07 | Como administrador inicio sesión, trato de crear un post en Ghost con titulo pero sin contenido y hago clic en publicar | Crear Posts 
EP_08 | Como administrador inicio sesión, trato de crear un post en Ghost con titulo vacio pero con contenido y hago clic en publicar | Crear Posts 
EP_09 | Como administrador inicio sesión, creo un tag en Ghost exitosamente y lo veo en el listado de tags| Crear Tags 
EP_10 | Como administrador inicio sesión, trato de crear un tag en Ghost sin descripción y hago clic en guardar| Crear Tags 
EP_11 | Como administrador inicio sesión, trato de crear un tag en Ghost sin titulo pero con descripción y hago clic en guardar| Crear Tags 
EP_12 | Como administrador inicio sesión, trato de crear un tag en Ghost con titulo pero con una descripción excesivamente larga| Crear Tags 
EP_17 | Como administrador inicio sesión, trato de crear un post en Ghost con titulo vacio pero con contenido y hago clic en publicar | Crear Posts 
EP_18 | Como administrador inicio sesión, cuando no hay Members me agrego a mi mismo | Crear Member
EP_19 | Como administrador inicio sesión, no puedo crear un nuevo member sin haber completado el campo de Email.  | Crear Member
EP_20 | Como administrador inicio sesión, puedo completar todos los campos de la sección ENGAGEMENT del formulario de nuevo miembro.  | Crear Member
EP_21 | Como administrador inicio sesión, puedo crear un usuario desactivando la opción de Newsletter. (WIP)  | Crear Member

## Resumen pros y contras

### Kraken

**Pros**
- **Es muy descriptivo.**
- **Pruebas multiplataforma:** Kraken permite ejecutar pruebas tanto en entornos móviles como en web, lo cual es útil si se necesita validar que Ghost funcione en dispositivos móviles o navegadores específicos.
- **Soporte para BDD con Cucumber:** Kraken se integra con Cucumber, permitiendo escribir pruebas en lenguaje Gherkin. Esto facilita la colaboración entre el equipo técnico y los stakeholders, lo que es beneficioso si los escenarios de prueba (como crear posts y tags) necesitan ser validados y comprendidos por diferentes miembros del equipo.
- **Modularidad para diferentes credenciales:** Kraken permite el uso de diferentes archivos de configuración o variables de entorno, lo que facilita ejecutar pruebas con múltiples usuarios o perfiles, útil si en Ghost CMS se prueban roles específicos (como administradores o editores).

**Contras**
- **Muy poca documentación.**
- **Configuración más compleja:** Kraken requiere una configuración y mantenimiento más detallados, lo que puede ser menos eficiente que Cypress al trabajar con pruebas repetitivas de UI en Ghost.
- **Tiempo de desarrollo de pruebas más largo:** La estructura y precisión de Kraken, aunque ideal para pruebas detalladas, puede aumentar el tiempo necesario para desarrollar pruebas, lo cual es menos ideal si se busca automatizar rápidamente la creación y verificación de funcionalidades en Ghost.
- **Debugging menos intuitivo:** A diferencia de Cypress, Kraken no tiene una interfaz visual de ejecución de pruebas. Esto hace que el proceso de debugging sea más complejo, ya que requiere revisar los logs o hacer capturas de pantalla para identificar problemas.
- **Se vuelve complejo la instalación de librerías cómo WebDriver/Global utils, y es confuso ya que en el fondo Kraken usa WebDriver.
- **La documentación no explica todos los métodos de su API o cómo usarlos para generar aplicaciones escalables y funciones reutilizables 

### Cypress

**Pros**
- **Muy buena documentación.**
- **Configuración y uso intuitivo:** Cypress es fácil de configurar y tiene una curva de aprendizaje baja, lo que permite iniciar pruebas rápidamente.
- **Velocidad y eficiencia en la creación de tests:** Cypress permite ejecutar pruebas en tiempo real y proporciona una interfaz visual que facilita la depuración. Esto es útil al crear y probar la interfaz de administración de Ghost, ya que se pueden ver los cambios de inmediato.
- **Buen manejo de interacciones complejas de UI:** Cypress maneja bien los formularios de entrada de texto, clics y cambios de estado. Para crear y verificar posts, tags u otras funcionalidades, Cypress facilita simular la interacción de un usuario real que introduce títulos, contenido y etiquetas, y luego verifica que estos aparezcan correctamente en la lista.

**Contras**
- **Requiere configuraciones adicionales en algunos casos.**
- **Limitaciones en pruebas paralelas:** Cypress tiene limitaciones en la ejecución de pruebas en paralelo sin configuraciones adicionales, lo que puede ser una desventaja al ejecutar un gran número de pruebas (por ejemplo, varios tipos de posts o tags con distintos estados).
- **Problemas potenciales con datos persistentes:** Cypress no tiene un control nativo de datos en la base de datos de Ghost, lo cual puede ser un desafío si se desea que las pruebas sean completamente independientes y no dejen registros persistentes después de cada ejecución.
