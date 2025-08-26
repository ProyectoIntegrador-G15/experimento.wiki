
# Definición de Herramientas, Frameworks y Ambientes

Este documento describe la selección de tecnologías para el desarrollo, prueba y despliegue de nuestro proyecto, con el objetivo de estandarizar el stack tecnológico y optimizar los flujos de trabajo.

---

## Framework para el Componente Web: Angular

El componente web será desarrollado utilizando Angular. Esta decisión se basa en la sólida experiencia del equipo con el framework, lo que nos permite minimizar la curva de aprendizaje y acelerar el tiempo de desarrollo.

Además, Angular ofrece beneficios significativos que se alinean con los objetivos del proyecto:

* Arquitectura robusta y escalable: Su estructura basada en componentes y módulos facilita la organización del código, promueve la reutilización y simplifica el mantenimiento a largo plazo.
* Ecosistema completo: Incluye herramientas integradas para enrutamiento, gestión de estado y cliente HTTP, lo que reduce la dependencia de librerías de terceros.
* Fuertemente tipado con TypeScript: Mejora la calidad del código, facilita la refactorización y permite detectar errores en tiempo de compilación, no en producción.
* Alto rendimiento: Gracias a su mecanismo de detección de cambios optimizado y compilación.

### Herramientas de Testing para Angular

Para asegurar la calidad del componente web, se utilizará el conjunto de herramientas estándar del ecosistema de Angular:

* Jasmine: Es el framework principal para escribir las pruebas unitarias. Su sintaxis clara y expresiva (BDD - Behavior-Driven Development) facilita la creación de tests legibles.
* Karma: Es el ejecutor de pruebas (test runner) que nos permitirá correr los tests de Jasmine en navegadores reales, automatizando el proceso y agilizando la detección de fallos de integración.

### Herramienta de Internacionalización (i18n)

Se utilizará el módulo `@angular/localize`, la solución nativa de Angular para la internacionalización. Esta herramienta está profundamente integrada en el framework.

---

## Framework para el Componente Móvil: Ionic

Para la construcción del componente móvil se ha seleccionado **Ionic**. Esta elección se fundamenta en su capacidad para crear aplicaciones multiplataforma de alta calidad (iOS, Android y Web) a partir de una única base de código, utilizando tecnologías web estándar como HTML, CSS y JavaScript. Esto reduce drásticamente los costos y tiempos de desarrollo.

Otras ventajas clave de Ionic incluyen:

**Recarga en Vivo (Live Reload):** Permite a los desarrolladores ver los cambios en el código reflejados en la aplicación casi instantáneamente en un navegador o dispositivo, agilizando la creación de interfaces y la corrección de errores.
**Componentes de UI Adaptables:** Ofrece un completo catálogo de componentes de interfaz de usuario (UI) pre-construidos que se adaptan automáticamente a las guías de estilo de cada plataforma (iOS y Android), asegurando una experiencia de usuario nativa y consistente.
**Rendimiento Cercano al Nativo:** Al ejecutarse dentro de un contenedor nativo como Capacitor, las aplicaciones de Ionic pueden acceder a las funcionalidades nativas del dispositivo, logrando un rendimiento fluido y rápido para la mayoría de las aplicaciones.

### Herramientas de Testing para Ionic

Ionic, al basarse en tecnologías web, se beneficia de un ecosistema de pruebas maduro y robusto:

**Unit Tests:** Se utilizan herramientas como **Jest** o **Karma** para probar la lógica de negocio, servicios o componentes individuales de forma aislada.  
**Component Tests:** Frameworks como **Cypress** o **Playwright** permiten montar y probar componentes de la interfaz de usuario para verificar que se renderizan y responden a interacciones correctamente en un entorno controlado.  
**End-to-End (E2E) Tests:** Herramientas como **Cypress** o **Appium** se usan para probar flujos completos de la aplicación en un dispositivo real o emulador, asegurando que todas las partes funcionen juntas como se espera.  

### Herramienta de Internacionalización (i18n)

El ecosistema de Ionic ofrece librerías populares y bien documentadas para la internacionalización, como **`ngx-translate`** (para proyectos con Angular) o **`react-i18next`** (para proyectos con React), que permiten una implementación robusta y flexible para adaptar la aplicación a múltiples idiomas y regiones.

---

## Ambiente Cloud: Google Cloud Platform (GCP)

La infraestructura del proyecto residirá en Google Cloud Platform (GCP). Se ha elegido GCP por su escalabilidad, seguridad, su amplio portafolio de servicios gestionados y las sinergias con otras herramientas de Google.

### Herramientas de Testing para el Backend y Servicios

Para garantizar la fiabilidad y el rendimiento de los servicios desplegados en GCP, se utilizarán las siguientes herramientas:

* Postman: Se empleará para las pruebas de API y servicios web. Nos permitirá crear y ejecutar colecciones de pruebas para validar el correcto funcionamiento de los endpoints.
* JMeter: Será la herramienta seleccionada para la ejecución de pruebas de rendimiento. Con JMeter realizaremos pruebas de carga para medir el comportamiento del sistema bajo una concurrencia de usuarios esperada y pruebas de estrés para identificar el punto de quiebre de la aplicación y asegurar su resiliencia.


### Flexibilidad de la Plataforma Cloud

Aunque hemos estandarizado el desarrollo del backend con NestJS para mantener la coherencia y aprovechar las habilidades del equipo, es importante destacar que nuestra elección de **Google Cloud Platform (GCP)** nos proporciona una gran flexibilidad tecnológica. Servicios como Cloud Run, App Engine o Google Kubernetes Engine son agnósticos al lenguaje, lo que nos permitiría desarrollar microservicios en otros lenguajes (como Python) si un caso de uso particular lo requiriera.

---

## Framework para el Backend: NestJS

Para el desarrollo del backend, se ha seleccionado **NestJS**, un framework progresivo de Node.js para construir aplicaciones del lado del servidor eficientes, escalables y fiables. Su elección se alinea estratégicamente con nuestra selección de Angular para el frontend.

Las principales ventajas que aporta NestJS al proyecto son:

* **Sinergia con Angular:** NestJS está fuertemente inspirado en la arquitectura de Angular (módulos, proveedores, controladores) y utiliza **TypeScript** por defecto.
* **Arquitectura Estructurada:** Impone una estructura de proyecto organizada y modular, lo que simplifica la colaboración, el mantenimiento y la escalabilidad de la aplicación a medida que crece en complejidad.
* **Ecosistema Extensible:** Se integra de forma nativa con las herramientas más populares del ecosistema de Node.js (como Express o Fastify) y facilita la incorporación de bases de datos, sistemas de autenticación y otras tecnologías a través de sus módulos dedicados.
* **Alta Testabilidad:** Su arquitectura, basada en Inyección de Dependencias, hace que el código sea inherentemente fácil de probar, permitiendo la creación de pruebas unitarias y de integración robustas.
