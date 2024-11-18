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