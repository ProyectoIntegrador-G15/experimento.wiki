
# Definición de Herramientas, Frameworks y Ambientes

Este documento describe la selección de tecnologías para el desarrollo, prueba y despliegue de nuestro proyecto, con el objetivo de estandarizar el stack tecnológico y optimizar los flujos de trabajo.

---

## Framework para el Componente Web: Angular

El componente web será desarrollado utilizando Angular. Esta decisión se basa en la sólida experiencia del equipo con el framework, lo que nos permite minimizar la curva de aprendizaje y acelerar el tiempo de desarrollo.

Además, Angular ofrece beneficios significativos que se alinean con los objetivos del proyecto:

* Arquitectura robusta y escalable: Su estructura basada en componentes y módulos facilita la organización del código, promueve la reutilización y simplifica el mantenimiento a largo plazo.
* Ecosistema completo: Incluye herramientas integradas para enrutamiento, gestión de estado y cliente HTTP, lo que reduce la dependencia de librerías de terceros.
* Tipado estático con TypeScript: Mejora la calidad del código, facilita la refactorización y permite detectar errores en tiempo de compilación, no en producción.
* Alto rendimiento: Gracias a su mecanismo de detección de cambios optimizado y compilación Ahead-of-Time (AOT).

### Herramientas de Testing para Angular

Para asegurar la calidad del componente web, se utilizará el conjunto de herramientas estándar del ecosistema de Angular:

* Jasmine: Es el framework principal para escribir las pruebas unitarias. Su sintaxis clara y expresiva (BDD - Behavior-Driven Development) facilita la creación de tests legibles.
* Karma: Es el ejecutor de pruebas (test runner) que nos permitirá correr los tests de Jasmine en navegadores reales, automatizando el proceso y agilizando la detección de fallos de integración.

### Herramienta de Internacionalización (i18n)

Se utilizará el módulo `@angular/localize`, la solución nativa de Angular para la internacionalización. Esta herramienta está profundamente integrada en el framework y permite:
* Extraer texto a archivos de traducción estándar (XLIFF, JSON).
* Gestionar múltiples idiomas de forma eficiente sin impactar el rendimiento.
* Simplificar el proceso de localización para diferentes regiones.

---

## Framework para el Componente Móvil: Flutter

Para la construcción del componente móvil se ha seleccionado Flutter. Esta elección se fundamenta en su capacidad para crear aplicaciones nativas multiplataforma (iOS y Android) a partir de una única base de código, lo cual reduce drásticamente los costos y tiempos de desarrollo.

Otras ventajas clave de Flutter incluyen:

* Desarrollo rápido con Hot Reload: Permite a los desarrolladores ver los cambios en el código reflejados en la aplicación casi instantáneamente, agilizando la creación de interfaces y la corrección de errores.
* UI expresiva y flexible: Ofrece un completo catálogo de widgets personalizables que aseguran una interfaz de usuario atractiva y consistente en ambas plataformas.
* Rendimiento nativo: El código se compila directamente a código máquina ARM, lo que garantiza un rendimiento fluido y rápido, cercano al de una aplicación nativa.

### Herramientas de Testing para Flutter

Flutter proporciona un ecosistema de pruebas integrado y completo:

* Unit Tests (`flutter_test`): Para probar métodos, funciones o clases individuales sin dependencias externas.
* Widget Tests (`flutter_test`): Para verificar que los widgets de la UI se renderizan y responden a interacciones correctamente en un entorno de prueba.
* Integration Tests (`integration_test`): Para probar flujos completos de la aplicación en un dispositivo real o emulador, asegurando que todas las partes funcionen juntas como se espera.

### Herramienta de Internacionalización (i18n)

Se gestionará la internacionalización utilizando el paquete oficial `intl` junto con `flutter_localizations`. Esta combinación permite:
* Definir mensajes y formatos de fecha/número específicos para cada idioma.
* Generar automáticamente el código necesario para las traducciones a partir de archivos `.arb`.
* Integrar fácilmente nuevos idiomas en la aplicación.

---

## Ambiente Cloud: Google Cloud Platform (GCP)

La infraestructura del proyecto residirá en Google Cloud Platform (GCP). Se ha elegido GCP por su escalabilidad, seguridad, su amplio portafolio de servicios gestionados (como Cloud Run, Firestore y Cloud Functions) y las sinergias con otras herramientas de Google.

### Herramientas de Testing para el Backend y Servicios

Para garantizar la fiabilidad y el rendimiento de los servicios desplegados en GCP, se utilizarán las siguientes herramientas:

* Postman: Se empleará para las pruebas de API y servicios web. Nos permitirá crear y ejecutar colecciones de pruebas para validar el correcto funcionamiento de los endpoints (endpoints), verificar contratos (schemas), y automatizar pruebas de regresión.
* JMeter: Será la herramienta seleccionada para la ejecución de pruebas de rendimiento. Con JMeter realizaremos pruebas de carga para medir el comportamiento del sistema bajo una concurrencia de usuarios esperada y pruebas de estrés para identificar el punto de quiebre de la aplicación y asegurar su resiliencia.