## Hola! soy Matías

Cuando empecé a cursar Informática en la UNLP ya era profesor en Historia y magíster en Relaciones Internacionales. Venía trabajando con datos desde hacía varios años y en la carrera descubrí cuánto me gusta el desarrollo backend.

En diciembre de 2026 me recibí de **Analista Programador Universitario** en la Universidad Nacional de La Plata y sigo cursando la Licenciatura en Informática.

[Portfolio](https://matiascaubet.github.io/) · [LinkedIn](https://www.linkedin.com/in/matias-caubet/)

## Stack tecnológico

<table>
<tr>
  <th align="left" width="145">Backend</th>
  <td align="center" width="136"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/java/java-original.svg" width="25" height="25" alt="">&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/csharp/csharp-original.svg" width="25" height="25" alt="">&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/python/python-original.svg" width="25" height="25" alt=""></td>
  <td width="555">Java y Spring Boot - C# y ASP.NET Core - Python con Django, Django Ninja, FastAPI y Flask</td>
</tr>
<tr>
  <th align="left" width="145">IA agéntica</th>
  <td align="center" width="136"><img src="https://cdn.simpleicons.org/claude/D97757" width="25" height="25" alt="">&nbsp; <img src="https://cdn.simpleicons.org/opencode/788899" width="25" height="25" alt="">&nbsp; <img src="https://cdn.simpleicons.org/modelcontextprotocol/548AA6" width="25" height="25" alt=""></td>
  <td width="555">Claude Code - Codex - OpenCode - Model Context Protocol (MCP)</td>
</tr>
<tr>
  <th align="left" width="145">Datos y NLP</th>
  <td align="center" width="136"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/postgresql/postgresql-original.svg" width="25" height="25" alt="">&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/mysql/mysql-original.svg" width="25" height="25" alt="">&nbsp; <img src="https://cdn.simpleicons.org/spacy/09A3D5" width="25" height="25" alt=""></td>
  <td width="555">SQL - PostgreSQL - MySQL - ETL - spaCy - LLMs - Embeddings<br>Hibernate - Entity Framework Core - SQLAlchemy</td>
</tr>
<tr>
  <th align="left" width="145">Frontend</th>
  <td align="center" width="136"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/typescript/typescript-original.svg" width="25" height="25" alt="">&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/react/react-original.svg" width="25" height="25" alt="">&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/vuejs/vuejs-original.svg" width="25" height="25" alt=""></td>
  <td width="555">JavaScript - TypeScript - React - Vue 3</td>
</tr>
<tr>
  <th align="left" width="145">APIs y pruebas</th>
  <td align="center" width="136"><img src="https://cdn.simpleicons.org/swagger/73A839" width="25" height="25" alt="">&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/postman/postman-original.svg" width="25" height="25" alt="">&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/pytest/pytest-original.svg" width="25" height="25" alt=""></td>
  <td width="555">REST - Swagger / OpenAPI - OAuth 2.0 - JWT - Postman - pytest</td>
</tr>
<tr>
  <th align="left" width="145">Herramientas</th>
  <td align="center" width="136"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/git/git-original.svg" width="25" height="25" alt="">&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/gitlab/gitlab-original.svg" width="25" height="25" alt="">&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/docker/docker-original.svg" width="25" height="25" alt=""></td>
  <td width="555">Linux - Bash - Git - GitHub - GitLab - Docker - Docker Compose</td>
</tr>
</table>

## Proyectos

### [Laboratorio Exoma](https://github.com/MatiasCaubet/Laboratorio_exoma)

¿Qué pasa si hay que repetir una extracción y el paciente ya pagó el estudio?

Cuando desarrollamos el sistema de gestión para un laboratorio, con tres compañeros de la UNLP, tuvimos que resolver ese problema. Separamos el estudio de las muestras y de los lotes. Así, el paciente puede sacar otro turno sin volver a pagar y el laboratorio conserva el registro de lo que ya envió.

Trabajé en la reserva de turnos, las órdenes del día y los recorridos de los transportistas. También participé en el desarrollo del tablero de dirección y en la migración del almacén de datos. Usamos Django Ninja, PostgreSQL, React y TypeScript.

[Cómo funciona el sistema](https://matiascaubet.github.io/#exoma) · [Logística](https://github.com/MatiasCaubet/Laboratorio_exoma/tree/main/sistema/app/logistica) · [Proceso ETL](https://github.com/MatiasCaubet/Laboratorio_exoma/blob/main/sistema/app/almacen/etl.py) · [Métricas](https://github.com/MatiasCaubet/Laboratorio_exoma/tree/main/sistema/app/metricas)

### Un buscador de síntomas

En Historia podés pasar por alto una fuente porque quien la escribió usó otras palabras para referirse a lo que estás buscando. Cuando me tocó desarrollar un [buscador de síntomas](https://matiascaubet.github.io/#desarrollos), me encontré con un problema bastante parecido.

Si un paciente dice «tengo chuchos de frío», ¿cómo hacés para que el buscador encuentre «escalofríos»?

Lo que más me interesó fue determinar en qué casos hacía falta recurrir al modelo. Para las coincidencias exactas, las palabras incompletas y buena parte de los errores de escritura me alcanzaba con PostgreSQL. Dejé los *embeddings* para las búsquedas que requerían interpretar el sentido de la frase. En todos los casos, el resultado tenía que estar en el catálogo.

Con la cuantización reduje el tamaño del modelo de 118 a 35 MB. En las pruebas, cada consulta pasó de tardar entre 5 y 8 segundos a resolverse en medio segundo.

### Otros proyectos

- **[Sistema de gestión para un gimnasio](https://github.com/TomasMessineo/sistema-actividades-is2)**. Trabajé en el relevamiento de requerimientos y en el backend con Spring Boot. Me ocupé de las clases recurrentes y de evitar que a un profesor le asignaran dos clases en el mismo horario.
- **[EventHub](https://github.com/MatiasCaubet/DotNet/tree/main/EventHub)**. Desarrollé una API en C# y .NET para gestionar eventos y entradas, con autenticación mediante JWT y persistencia en PostgreSQL.
- **[Supermercado API](https://github.com/MatiasCaubet/SpringBoot/tree/main/supermercado)** y **[Notes App](https://github.com/MatiasCaubet/SpringBoot/tree/main/Note)**. Dos proyectos personales en Java y Spring Boot. En el primero trabajé con DTOs y en el segundo integré la API con React.
