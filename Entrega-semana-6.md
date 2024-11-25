Para esta entrega hemos usado ResembleJS en combinación con Kraken y Backstop con Cypress.

# ResembleJS

Una vez creadas las imágenes desde la herramienta de pruebas se considera que ResembleJS es muy rápido y eficiente en generar una nueva imagen comparativa, haciendo uso de NodeJS para encontrar las carpetas y archivos creados dinámicamente que son necesarios para generar los nuevos reportes HTML. 
Además es una herramienta sencilla de usar, con una fácil implementación y sería recomendable para usar en el futuro debido a su sencilla integración con NodeJS.

# BackstopJS

Requiere de una configuración más compleja, es bueno para aplicaciones en las cuales el tester ya sabe las URL con datos completos de las cuales quiere generar screenshots a partir de 2 URLs estáticas, sin completar formularios. De otra forma se debe integrar muy bien con herramientas cómo Playwright.
Su configuración para decidir de donde tomar screenshots ya generados anteriormente se puede volver compleja para un desarrollador con poco conocimiento de estas herramientas. Por lo tanto su integración de pruebas con NodeJS también requiere de más conocimientos en el área y de una curva de aprendizaje más grande. 


## Incidencias encontradas
https://github.com/dfzapataUniAndes/Prueba-E2E-en-la-ABP/issues/1


## Registro diferencias visuales:

1. https://github.com/dfzapataUniAndes/Prueba-E2E-en-la-ABP/issues/2
2. https://github.com/dfzapataUniAndes/Prueba-E2E-en-la-ABP/issues/3
3. https://github.com/dfzapataUniAndes/Prueba-E2E-en-la-ABP/issues/4
4. https://github.com/dfzapataUniAndes/Prueba-E2E-en-la-ABP/issues/5
5. https://github.com/dfzapataUniAndes/Prueba-E2E-en-la-ABP/issues/6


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
