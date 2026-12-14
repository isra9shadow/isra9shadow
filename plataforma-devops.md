# Cómo pruebo, despliego y respaldo mis proyectos

Por afición mantengo varias aplicaciones mías en un servidor propio. Aquí cuento qué he montado, por qué y qué le falta.

## El recorrido de un cambio

1. **Auditoría de dependencias** (Composer y, donde hay front, npm).
2. **Análisis estático** con PHPStan, entre el nivel 5 y el 10 según el proyecto.
3. **Tests** con PHPUnit o Pest.
4. **SonarQube.** El código nuevo no puede traer incidencias, bajar del 80 % de cobertura ni superar el 3 % de duplicación. Si no cumple, Jenkins para ahí.
5. **Copia de la base de datos.** Si la copia falla, no se migra.
6. **Despliegue** de la imagen Docker, migraciones, healthcheck y prueba de humo.
7. **Vuelta atrás.** En tres proyectos, si algo falla se recupera sola la imagen anterior.

Cinco proyectos PHP siguen este recorrido. El orden exacto cambia entre ellos: en dos se prueban además las migraciones contra un MySQL 8 vacío y la web desplegada con Playwright.

## Datos

- **MySQL 8.4** para las aplicaciones web.
- **PostgreSQL 17 con pgvector** para servicios y búsqueda, con una base de datos y un usuario por aplicación. Así, un fallo en una no da acceso a las demás.
- **Redis** en las aplicaciones que lo necesitan.

## Copias

- Volcado diario de las bases de datos. Valido el contenido, porque un fichero que existe puede estar a medias.
- Copia diaria con restic, con retención de 7 días, 4 semanas y 6 meses.
- Segunda copia en otro equipo que solo admite añadir. Desde el servidor no se puede borrar.
- Restauración probada el 29 de octubre de 2026 en contenedores vacíos.

## Lo que aprendí por las malas

**Un control en verde puede no estar mirando nada.** El escáner de SonarQube no podía leer el informe de cobertura por un problema de permisos. En vez de fallar, no evaluaba esa condición y el proyecto aprobaba. Ahora el análisis se detiene si falta el informe o no se puede leer.

**Volver a la imagen anterior no deshace la base de datos.** Por eso la copia previa a migrar es obligatoria y no una opción.

**Una copia no existe hasta que se restaura.** El mismo día que monté las copias probé a recuperar cuatro bases de datos en un MySQL vacío y comprobé que estaban todas las tablas.

## Límites conocidos

- La segunda copia está en el mismo sitio que el servidor. Me falta una copia externa.
- Es un único servidor, sin alta disponibilidad.
- La vuelta automática está en tres proyectos, no en todos.
