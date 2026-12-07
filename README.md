# Capit@l Humano · Sistema de Gestión de Evaluaciones de Perfiles

[![CI](https://github.com/radawski/CapitalHumano/actions/workflows/ci.yml/badge.svg)](https://github.com/radawski/CapitalHumano/actions/workflows/ci.yml)
![Java 21](https://img.shields.io/badge/Java-21-orange?logo=openjdk)
![Jakarta EE](https://img.shields.io/badge/Jakarta%20Servlet%20%2F%20JSP-Tomcat%2010.1-yellow?logo=apachetomcat)
![PostgreSQL 16](https://img.shields.io/badge/PostgreSQL-16-336791?logo=postgresql)
![JUnit 5](https://img.shields.io/badge/tests-JUnit%205-25A162?logo=junit5)

Aplicación web para una consultora de recursos humanos del sector TIC: los consultores arman evaluaciones de competencias para un puesto, los candidatos completan un cuestionario generado al azar y el sistema calcula los resultados y emite un **orden de mérito** de los candidatos.

Es el trabajo práctico integrador de **Diseño de Sistemas (UTN, 2026)**. El proyecto recorre el ciclo completo: análisis, diseño orientado a objetos (diagramas de clases, secuencia, DER y despliegue en UML) e implementación fiel a ese diseño, con Java puro, **sin frameworks**.

![Orden de mérito](docs/capturas/06-orden-merito.png)

---

## ✨ Funcionalidades

| Rol | Caso de uso | Qué hace |
|---|---|---|
| Consultor / Candidato | **CU001** Autenticar | Login del consultor contra LDAP (simulado) y del candidato con documento + clave. |
| Consultor | **CU020 · CU021 · CU023** Preguntas | Búsqueda por competencia y factor, alta con ponderaciones (con generación asistida por IA simulada) y baja lógica con auditoría. |
| Consultor | **CU025** Evaluar candidatos | Asigna un puesto a varios candidatos, genera sus claves de acceso y las exporta a Excel. |
| Candidato | **CU026** Completar cuestionario | Sorteo de preguntas por competencia, wizard por bloques con control de tiempo y estados, y cálculo de resultados. |
| Consultor | **CU028** Orden de mérito | Busca puestos, selecciona evaluaciones, ordena a los candidatos según los mínimos del puesto y genera una versión imprimible. |

---

## 🖼️ Capturas

| Ingreso | Menú del consultor |
|---|---|
| ![Ingreso al sistema](docs/capturas/01-ingreso.png) | ![Menú principal](docs/capturas/02-menu-consultor.png) |
| **Gestión de preguntas** | **Claves generadas para los candidatos** |
| ![Gestión de preguntas](docs/capturas/03-gestion-preguntas.png) | ![Evaluar candidatos](docs/capturas/04-evaluar-candidatos.png) |
| **Cuestionario del candidato** | **Orden de mérito** |
| ![Cuestionario](docs/capturas/05-cuestionario.png) | ![Orden de mérito](docs/capturas/06-orden-merito.png) |

---

## 🛠️ Stack

| Capa | Tecnología |
|---|---|
| Lenguaje | Java 21 |
| Web | Jakarta Servlet 6 + JSP 3.1 + JSTL, desplegado como `.war` en Tomcat 10.1 |
| Persistencia | PostgreSQL 16 con **JDBC puro** (`java.sql`) y patrón DAO |
| Exportación | Apache POI (Excel) |
| Build y tests | Maven (wrapper incluido) · JUnit 5 |
| CI | GitHub Actions: compila y corre los tests en cada PR |

La decisión de no usar Spring ni un ORM fue deliberada: el diagrama de despliegue fija la tecnología y el objetivo era que cada clase del código se correspondiera 1 a 1 con una clase del diseño.

---

## 🏗️ Arquitectura

Arquitectura en capas basada en el patrón **Boundary-Control-Entity**:

```mermaid
flowchart LR
    U([Usuario]) --> P["Pantallas<br/>HttpServlet + JSP"]
    P --> G["Controladores<br/>Gestor*"]
    G --> D["Dominio<br/>entidades, State, Observer"]
    G --> S["Servicios<br/>interfaces"]
    S --> A["Adapters<br/>LDAP, Excel, CSV, IA"]
    G --> R["Persistencia<br/>DAO + JDBC"]
    R --> DB[(PostgreSQL)]
```

| Paquete | Responsabilidad |
|---|---|
| `pantallas` | Un `HttpServlet` por `<<boundary>>` del diagrama, con su vista JSP |
| `controladores` | Los `<<control>>` (`Gestor*`): orquestan cada caso de uso |
| `dominio` | Entidades del negocio y su comportamiento |
| `servicios` | Interfaces hacia sistemas externos |
| `adapters` | Implementaciones de esas interfaces, estrategias, Builder y Factory |
| `persistencia` | Interfaces `<<DAO>>` y sus implementaciones `Jdbc*DAO` |
| `dtos` | Objetos de transferencia entre capas |

Un `ServletContextListener` (`InicializadorAplicacion`) arma el grafo de objetos al arrancar —DAOs, adaptadores y gestores— y cada pantalla obtiene su gestor desde el `ServletContext`: inyección de dependencias manual, sin contenedor.

### Patrones de diseño aplicados

- **State**: ciclo de vida del cuestionario (`Activo`, `EnProceso`, `Completo`, `Incompleto`, `SinContestar`).
- **Observer**: auditoría de las acciones del consultor (`SujetoAuditable` / `RegistradorAuditoria`).
- **Strategy**: autenticación de consultores (LDAP) y de candidatos (clave).
- **Builder** y **Factory**: construcción del cuestionario a partir del sorteo de preguntas.
- **Adapter**: integración con LDAP, generación de preguntas por IA y exportación a Excel/CSV.
- **DAO**: acceso a datos desacoplado del dominio.

### Del diseño al código

- Las asociaciones del diagrama son atributos con el mismo nombre que el extremo navegable; las clases de asociación (`PonderacionPuesto`, `PreguntaValorOpcion`) se modelan como `Map`.
- Los tipos UML se traducen a `java.time` (`LocalDateTime`, `LocalDate`, `Duration`) y `java.util.UUID`.
- Las entidades tienen un *constructor de reconstrucción* para que los DAO armen objetos leídos de la base sin exponer setters.
- Una firma del diagrama de clases no se cambia sin actualizar el `.puml` en el mismo PR (label `cambio-de-diseño`).

---

## 🚀 Cómo ejecutarlo

Requisitos: **JDK 21+** y **PostgreSQL 16** (o Docker). No hace falta instalar Maven.

1. **Base de datos.** Recreá la base `capital_humano` con el esquema y los datos de prueba:
   ```powershell
   .\db\reset-db.ps1          # Linux/macOS: ./db/reset-db.sh
   ```
   Detalles y escenarios de prueba en [`db/README.md`](db/README.md).
2. **Levantar la app** (descarga un Tomcat 10.1 y despliega el `.war`):
   ```powershell
   .\mvnw.cmd package cargo:run   # Linux/macOS: ./mvnw package cargo:run
   ```
3. Abrí <http://localhost:8080/capital-humano/> e ingresá con el consultor de prueba **`consultor` / `consultor`**.

Si tu usuario de PostgreSQL no es `postgres`/`postgres`, creá un `application-local.properties` (ignorado por git) con las claves a pisar y pasalo con `-Dcapitalhumano.config=<ruta>` o con la variable `CAPITALHUMANO_CONFIG`.

### Tests

```powershell
.\mvnw.cmd verify
```

Tests unitarios con JUnit 5 sobre el dominio y los casos de uso principales: sorteo de preguntas, wizard de bloques, cálculo de resultados, reglas de acceso, transiciones de estado y orden de mérito.

---

## 👥 Equipo y forma de trabajo

Proyecto del **Grupo 26** · Diseño de Sistemas · UTN · 2026.

- Agustín Radawski
- Tomás Giupponi
- Facundo Blanco
- Valentino Martinez

Trabajamos con **GitHub Flow**: una issue por tarea, una rama `feature/<n>-<desc>` por issue, PR con revisión y CI en verde antes de mergear (squash).

---

## 📚 Alcance

Se implementaron los casos de uso definidos para la entrega final. Otras funciones del diseño (importación de candidatos CU006, exportación de resultados CU007, modificación de preguntas CU022, reporte comparativo CU027, finalización automática de cuestionarios vencidos CU032 y los ABM de catálogos) tienen sus clases y contratos creados según el diagrama, pero quedaron fuera del alcance de la entrega.

El manual de uso por caso de uso, la tabla de trazabilidad diseño → código y el checklist de la entrega están en [`docs/documentacion-sistema.md`](docs/documentacion-sistema.md).
