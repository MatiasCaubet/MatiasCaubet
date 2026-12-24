<img src="./perfil.svg" width="100%" alt="Matías Caubet · Backend, datos e IA agéntica">

[Portfolio](https://matiascaubet.github.io/) &nbsp; · &nbsp; [LinkedIn](https://www.linkedin.com/in/matias-caubet/) &nbsp; · &nbsp; [Proyectos](#proyectos)

Soy **Analista Programador Universitario** por la Universidad Nacional de La Plata y sigo cursando la Licenciatura en Informática.

Llegué a la informática desde la Historia y las Relaciones Internacionales. En ese recorrido descubrí cuánto me gusta el **desarrollo backend** y el **trabajo con datos**. Me interesa entender cómo trabajan las personas que van a usar un sistema y traducir esas necesidades en reglas de negocio.

En un sistema de gestión de laboratorio que desarrollamos en equipo, por ejemplo, tuvimos que resolver qué hacer cuando un paciente necesitaba repetir una extracción. El sistema debía registrar una nueva muestra, conservar el historial del estudio y evitar un segundo cobro.

## Cómo trabajo con inteligencia artificial

**IA agéntica.** Trabajo con Claude Code y OpenCode. Documento los requerimientos y las decisiones de diseño en el repositorio para que los agentes tengan ese contexto al implementar una funcionalidad o proponer casos de prueba. Después reviso el código y verifico que contemple tanto el circuito habitual como sus excepciones.

**Procesamiento del lenguaje natural.** En un proyecto de investigación de la Facultad de Informática de la UNLP colaboro en el desarrollo de un [microservicio que identifica oraciones impersonales en inglés](https://github.com/reqwithnlp-dotcom/Uso-de-NLP-AI-y-LLMs-a-textos-semiestructurados-para-mejorar-la-calidad-y-extraer-informacion/tree/main/oraciones-impersonales). El servicio analiza la estructura de cada oración con spaCy y recurre a un clasificador entrenado con un corpus propio cuando las reglas dejan el caso sin resolver.

## Tecnologías que utilizo

| Área | Tecnologías y herramientas |
| --- | --- |
| **Backend** | Java · Spring Boot · C# · ASP.NET Core · Python · Django · Django Ninja · FastAPI · Flask |
| **Datos** | SQL · PostgreSQL · MySQL · Hibernate · Entity Framework Core · SQLAlchemy · ETL |
| **IA y NLP** | Claude Code · OpenCode · MCP · spaCy · LLMs · Embeddings |
| **APIs y pruebas** | REST · OpenAPI · OAuth 2.0 · JWT · Postman · pytest |
| **Frontend** | JavaScript · TypeScript · React · Vue 3 |
| **Herramientas** | Git · GitHub · GitLab · Docker · Docker Compose |

## Proyectos

**[Búsqueda semántica de síntomas](https://matiascaubet.github.io/#desarrollos)**  
¿Cómo encontrar «escalofríos» si alguien escribe «chuchos de frío»? Desarrollé un buscador que primero consulta el catálogo en PostgreSQL y recurre a embeddings cuando la búsqueda por texto resulta insuficiente. En las pruebas, la cuantización permitió reducir el tamaño del modelo de **118 a 35 MB** y el tiempo de respuesta de **5–8 segundos a unos 0,5 segundos**.

**[EventHub](https://github.com/MatiasCaubet/DotNet/tree/main/EventHub)**  
API REST para gestionar eventos y entradas. Implementé la autenticación con JWT y la persistencia en PostgreSQL con Entity Framework Core. La API está documentada con Swagger.

**[Supermercado API](https://github.com/MatiasCaubet/SpringBoot/tree/main/supermercado)**  
Desarrollé en Java y Spring Boot una API para gestionar productos, sucursales y ventas. Usé DTOs y mapeos explícitos para separar el modelo de datos de la información que devuelve cada consulta.

**[Sistema de gestión para un gimnasio](https://github.com/TomasMessineo/sistema-actividades-is2)**  
En este proyecto grupal trabajé en el relevamiento de requerimientos y en el backend con Spring Boot. Implementé las clases recurrentes y las validaciones para evitar que un profesor tuviera dos clases en el mismo horario.

**[Notes App](https://github.com/MatiasCaubet/SpringBoot/tree/main/Note)**  
Aplicación para organizar, etiquetar y archivar notas. Integré una API en Spring Boot con una interfaz en React y una base de datos MySQL.
