## 🚀 Proyectos Destacados

### 🍽️ Celis & Ud
> 🔒 *Repositorio universitario privado — Código fuente disponible bajo petición.*

Aplicación web enfocada en encontrar restaurantes sin gluten en la Comunidad de Madrid, con un sistema de gestión completo para usuarios y locales.

**Tecnologías:** ![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=flat&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/springboot-%236DB33F.svg?style=flat&logo=spring&logoColor=white) ![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=flat&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/css3-%231572B6.svg?style=flat&logo=css3&logoColor=white) ![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=flat&logo=docker&logoColor=white)

* **Buscador inteligente:** Filtrado de restaurantes por ciudad y tipo de comida.
* **Gestión de usuarios:** Sistema seguro de registro, inicio de sesión y base de datos relacional.
* **Infraestructura:** Contenerización con Docker para un despliegue ágil.

⭐ **Mi aportación principal:**
  - **Frontend de las páginas públicas principales:** Diseñé e implementé desde cero las vistas de mayor tráfico — página de inicio, listado de restaurantes y detalles de los restaurantes.
  - **Entidad Listas:** Desarrollé por completo la funcionalidad de listas personales de restaurantes: creación y eliminación de listas desde el perfil, y añadir o quitar restaurantes de una lista, integrando la lógica de negocio con las vistas dinámicas.
  - **Integración de ramas:** Actué como integrador del equipo, realizando los merges de las ramas de los compañeros y resolviendo conflictos, además de implementar el sistema de páginas de error personalizadas.

<img width="1130" height="1875" alt="localhost_8443_ (2)" src="https://github.com/user-attachments/assets/8009eb85-a323-461e-a53b-ab0b0c3661c6" />

*Vista principal de la aplicación*

<img width="1121" height="1784" alt="localhost_8443_restaurant_1" src="https://github.com/user-attachments/assets/a94fd2de-4c43-4802-93b4-6b5d56f8b5ee" />

*Página de detalles de restaurante*

---

### 🏦 BankingApp
> 🔒 *Repositorio universitario privado — Código fuente y reportes de QA disponibles bajo petición.*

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

*(Opcional: Añade aquí una captura de la app o de los pipelines en verde pasando los tests)*
