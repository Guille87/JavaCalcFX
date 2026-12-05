# TODO

<p align="center"><a href="../TODO.md">English</a> · <a href="TODO_es.md">Español</a></p>

Solo lo que está **abierto**, organizado como un tablero Trello. Una tarea vive
aquí **o** en la [hoja de ruta](ROADMAP_es.md) (ideas), nunca en las dos. Cuando
una tarea se termina *y se prueba* se borra de este archivo: si afecta al usuario
queda en el [CHANGELOG](CHANGELOG_es.md); si solo merece recordarse va a
[docs/HISTORIAL.md](HISTORIAL.md).

## En proceso / siguiente

_(Nada en proceso.)_

## Por hacer

Ordenado por prioridad dentro de cada área.

### Releases y CI

- [ ] **Rellenar el cuerpo del GitHub Release con el CHANGELOG.** En
      `.github/workflows/release.yml`, usar la sección de `CHANGELOG.md` de esa
      versión como cuerpo del Release, en lugar de dejarlo al mensaje de la
      etiqueta anotada (por eso el cuerpo de la `v0.2.0` es escueto). Hecho
      cuando la página del próximo release muestre su sección del CHANGELOG.
- [ ] **Umbral de cobertura que rompa el build.** Añadir el objetivo `check` de
      JaCoCo en `pom.xml` con una cobertura mínima (el valor está por acordar).
      Hecho cuando el build falle si la cobertura baja de ese umbral.
- [ ] **Convención de versión `-SNAPSHOT` entre releases.** Hoy la versión del
      build es siempre la del último tag. Decidir y aplicar un esquema
      `X.Y.Z-SNAPSHOT` en `pom.xml` y describir cuándo cambiarlo en
      [CONTRIBUTING](CONTRIBUTING_es.md). Hecho cuando un build hecho entre dos
      tags no se identifique como la versión ya publicada.
- [ ] **Empaquetado para Linux / macOS.** Ampliar `release.yml` más allá de
      `windows-latest` (`jpackage` necesita un runner de cada sistema y alguien
      que pueda probar el resultado). Hecho cuando una etiqueta adjunte también
      los artefactos de cada sistema que se soporte.

## Pruebas

Implementado, falta comprobarlo.

- [ ] **Versión que muestra «Acerca de» en una instalación** (por confirmar).
      «Acerca de» lee la versión de un `app.properties` filtrado por Maven.
      Instalar el `.msi` (o descomprimir la versión portable) de un release y
      comprobar que Ajustes → Acerca de muestra la versión correcta.
