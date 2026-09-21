## 🚀 Proyectos Destacados

### 🍽️ Celis & Ud

Aplicación web enfocada en encontrar restaurantes sin gluten en la Comunidad de Madrid, con un sistema de gestión completo para usuarios y locales.

**Tecnologías:** ![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=flat&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/springboot-%236DB33F.svg?style=flat&logo=spring&logoColor=white) ![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=flat&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/css3-%231572B6.svg?style=flat&logo=css3&logoColor=white) ![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=flat&logo=docker&logoColor=white)

* **Buscador inteligente:** Filtrado de restaurantes por ciudad y tipo de comida.
* **Gestión de usuarios:** Sistema seguro de registro, inicio de sesión y base de datos relacional.
* **Infraestructura:** Contenerización con Docker para un despliegue ágil.

⭐ **Mi aportación principal:**
  - **Frontend de las páginas públicas principales:** Diseñé e implementé desde cero las vistas de mayor tráfico — página de inicio, listado de restaurantes y detalles de los restaurantes.
  - **Entidad Listas:** Desarrollé por completo la funcionalidad de listas personales de restaurantes: creación y eliminación de listas desde el perfil, y añadir o quitar restaurantes de una lista, integrando la lógica de negocio con las vistas dinámicas.
  - **Integración de ramas:** Actué como integrador del equipo, realizando los merges de las ramas de los compañeros y resolviendo conflictos, además de implementar el sistema de páginas de error personalizadas.

---

### 🏦 BankingApp

Aplicación web bancaria para la gestión de transacciones y préstamos. Este proyecto destaca por su **fuerte enfoque en la calidad del software (QA) y la automatización (CI/CD)**.

**Tecnologías y Herramientas:** ![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=flat&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/springboot-%236DB33F.svg?style=flat&logo=spring&logoColor=white) ![JUnit](https://img.shields.io/badge/JUnit-25A162.svg?style=flat&logo=JUnit5&logoColor=white) ![Selenium](https://img.shields.io/badge/Selenium-43B02A.svg?style=flat&logo=Selenium&logoColor=white) ![SonarQube](https://img.shields.io/badge/SonarQube-4E9BCD.svg?style=flat&logo=SonarQube&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=flat&logo=githubactions&logoColor=white) ![Azure](https://img.shields.io/badge/azure-%230072C6.svg?style=flat&logo=microsoftazure&logoColor=white)

* **Testing Riguroso:** Pruebas unitarias (JUnit/Mockito) basadas en TDD y pruebas E2E automatizadas con Selenium WebDriver.
* **Calidad de Código:** Análisis estático constante con SonarQube para detectar y refactorización de *code smells*.
* **CI/CD Pipeline:** Flujo de trabajo automatizado en GitHub Actions (tests, build, publicación en Docker Hub).
* **Despliegue Cloud:** Integración continua en Microsoft Azure, verificada automáticamente con pruebas de humo (Smoke Tests).

⭐ **Mi aportación principal:**
  - **Eliminación de *code smells*:** Detecté y eliminé una variable local sin usar en el método de retirada de fondos, un caso de *dead code* detectado con SonarQube que ensuciaba la lógica y podía inducir a errores de interpretación.
  - **Pruebas unitarias:** Implementé el conjunto completo de tests del método de retirada de fondos, cubriendo importes inválidos, superación del límite máximo, fondos insuficientes y envío correcto de notificaciones, usando Mockito para aislar las dependencias.
  - **TDD — Cálculo del tipo de interés:** Apliqué el ciclo Red-Green-Refactor para implementar la lógica que calcula el tipo de interés como la suma del interés base del banco más el Euribor obtenido de una API externa, mockeando el servicio para garantizar pruebas deterministas.
  - **Prueba de sistema E2E (Selenium):** Verifiqué que el sistema rechaza correctamente una transferencia cuando no hay saldo suficiente, comprobando el mensaje de error y que el saldo permanece inalterado tras el intento fallido.

---

### 🐳 Container Scanner

Escaneo automatizado de vulnerabilidades en imágenes Docker con planes de mitigación generados por IA. Ejecuta Trivy contra una imagen, filtra las vulnerabilidades por severidad y usa Gemini para generar un diagnóstico y pasos concretos de remediación antes de que la imagen llegue a producción.

**Tecnologías:** ![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white) ![Trivy](https://img.shields.io/badge/Trivy-1904DA?logo=trivy&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-required-2496ED?logo=docker&logoColor=white) ![Gemini](https://img.shields.io/badge/Google%20Gemini-AI-8E75B2?logo=googlegemini&logoColor=white)

* **Escaneo automatizado:** Ejecuta Trivy sobre una imagen Docker y parsea el JSON de resultados.
* **Filtrado dinámico por severidad:** Aísla las vulnerabilidades `HIGH`/`CRITICAL` a partir de los pesos de severidad de Trivy.
* **Plan de mitigación con IA:** Envía las vulnerabilidades filtradas (top 5, para no saturar el prompt) a la API de Gemini, que actúa como un ingeniero DevSecOps y devuelve un resumen y 2 pasos concretos de solución.

---

### 🧪 Unit Test Generator

Generador de unit tests JUnit 5 + Mockito para clases Java, usando IA para redactar el código del test a partir del análisis estático de la clase.

**Tecnologías:** ![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white) ![Gemini](https://img.shields.io/badge/Google%20Gemini-AI-8E75B2?logo=googlegemini&logoColor=white)

* **Parseo de código Java:** Usa `javalang` para extraer el nombre de la clase, los parámetros del constructor con más parámetros y todos los métodos públicos con sus tipos.
* **Generación de tests con IA:** Construye un prompt con esa información y se lo pasa a Gemini, que redacta la clase de test completa siguiendo reglas estrictas: `@Mock` solo para dependencias complejas, patrón Given-When-Then (con sus excepciones para tests de excepción, funciones triviales y tests parametrizados), y cobertura de casos de éxito y de error.
* **Escritura automática del archivo:** Limpia el bloque de código devuelto por la IA (elimina el markdown ```java) y guarda el test como `<NombreClase>Test.java` en la carpeta `output/`.
