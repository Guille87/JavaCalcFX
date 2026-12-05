# JavaCalcFX — Calculadora Matemática

<p align="center"><a href="../README.md">English</a> · <a href="README_es.md">Español</a></p>

<p align="center">
  <a href="https://github.com/Guille87/JavaCalcFX/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/Guille87/JavaCalcFX/actions/workflows/ci.yml/badge.svg"></a>
  <a href="https://github.com/Guille87/JavaCalcFX/actions/workflows/ci.yml"><img alt="Cobertura" src="../.github/badges/jacoco.svg"></a>
  <a href="../LICENSE"><img alt="Licencia: MIT" src="https://img.shields.io/badge/License-MIT-yellow.svg"></a>
  <br/>
  <a href="https://github.com/Guille87/JavaCalcFX/graphs/contributors"><img alt="Colaboradores" src="https://img.shields.io/github/contributors/Guille87/JavaCalcFX"></a>
  <a href="https://github.com/Guille87/JavaCalcFX/issues"><img alt="Incidencias" src="https://img.shields.io/github/issues/Guille87/JavaCalcFX"></a>
  <a href="https://github.com/Guille87/JavaCalcFX/pulls"><img alt="Pull requests" src="https://img.shields.io/github/issues-pr/Guille87/JavaCalcFX"></a>
</p>

Aplicación de escritorio escrita en **Java 17** con **JavaFX 21** que reúne
varias calculadoras matemáticas de uso frecuente tras un menú común. Cada
herramienta valida los datos de entrada, ejecuta el cálculo fuera del hilo de la
interfaz para que la ventana nunca se congele y muestra el resultado (o un
mensaje de error legible) en la misma pantalla.

| Menú | Una calculadora |
|---|---|
| ![Menú](screenshots/menu.png) | ![Teorema de Pitágoras](screenshots/pythagorean-theorem.png) |

---

## Índice

- [Características](#características)
- [Flujo](#flujo)
- [Descarga (Windows)](#descarga-windows)
- [Requisitos](#requisitos)
- [Cómo ejecutar](#cómo-ejecutar)
- [Cómo empaquetar para Windows](#cómo-empaquetar-para-windows)
- [Cómo ejecutar los tests](#cómo-ejecutar-los-tests)
- [Arquitectura](#arquitectura)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Detalles de cada cálculo](#detalles-de-cada-cálculo)
- [Cómo añadir una calculadora nueva](#cómo-añadir-una-calculadora-nueva)
- [Contribución](#contribución)
- [Licencia y contacto](#licencia-y-contacto)

---

## Características

| Calculadora | Entrada | Resultado |
|---|---|---|
| **Teorema de Pitágoras** | Los dos catetos de un triángulo rectángulo (> 0) | Hipotenusa, área, perímetro y los dos ángulos agudos (α, β) en grados, con **paso a paso** opcional |
| **Área de un cilindro** | Radio y altura (≥ 0) | Área total de la superficie: `2·π·r·(r + h)`, con **paso a paso** opcional |
| **Año bisiesto** | Un año del calendario gregoriano (> 0) | Si el año es bisiesto o no |
| **Factorial** | Un entero entre `0` y `100 000` | `n!` con separadores de miles |
| **Múltiplo** | Dos enteros `a` y `b` | Si `a` es múltiplo de `b` |
| **Aprobado** | Cinco notas del alumno entre `0` y `10` | «Aprobado» / «Suspendido» y la nota media (aprueba con media ≥ 5) |
| **Ecuación de 2.º grado** | Los coeficientes `a` (≠ 0), `b` y `c` de `ax² + bx + c = 0` | Las dos raíces (reales, doble o complejas conjugadas), con el discriminante explicado y un **paso a paso** opcional |
| **Potencia** | Base y exponente (cualquier real) | `base^exponente` |
| **Raíz n-ésima** | Radicando y un índice entero ≥ 2 | La raíz; admite índices impares de radicando negativo (`∛-8 = -2`) |
| **MCD y MCM** | Dos enteros | El máximo común divisor y el mínimo común múltiplo |
| **¿Es primo?** | Un entero | Si es primo; si es compuesto, un divisor y la factorización |
| **Conversor de bases** | Un entero (prefijos `0b`/`0o`/`0x`, o decimal) | El número en binario, octal, decimal y hexadecimal |
| **Porcentaje** | Un porcentaje y una cantidad | El X % de la cantidad, con **paso a paso** opcional |
| **Regla de tres** | Tres valores `a`, `b`, `c` | `x = c·b/a` (regla de tres directa), con **paso a paso** opcional |
| **IMC** | Peso y altura, en sistema métrico (kg, cm) o imperial (lb, pies y pulgadas) | El índice de masa corporal y su categoría (peso insuficiente / normal / sobrepeso / obesidad) según la OMS |

Aspectos transversales a todas las pantallas:

- **Validación de dominio**: catetos y radios negativos, años ≤ 0, factoriales
  fuera de rango o divisores no válidos se rechazan con un mensaje claro en vez
  de un `stacktrace` o un resultado silenciosamente incorrecto.
- **Cálculo asíncrono**: cada operación corre en un `Task` sobre un hilo demonio.
  El botón «Calcular» se deshabilita mientras dura, la etiqueta muestra
  «Calculando…» y al navegar a otra pantalla el cálculo en curso se cancela.
- **Teclado**: pulsar <kbd>Enter</kbd> en cualquier campo equivale a pulsar
  «Calcular»; <kbd>Esc</kbd> vuelve al menú.
- **Copiar**: tras un cálculo, un botón «Copiar» pone el resultado en el
  portapapeles.
- **Historial**: los últimos cálculos quedan en una pantalla accesible desde la
  barra del menú; se recuerdan entre sesiones.
- **Formato numérico legible**: los decimales se muestran con `#,##0.####` en
  lugar de la representación cruda de `double`.
- **Idioma**: inglés o español, seleccionable desde el menú; la elección se
  recuerda para el siguiente arranque.
- **Tema claro u oscuro**: botón en la barra superior del menú; la elección se
  recuerda entre sesiones.
- **Ventana**: recuerda su tamaño y posición entre sesiones; al abrir un
  formulario el cursor ya está en el primer campo.
- **Última pantalla**: al arrancar vuelve a la calculadora que estuviera abierta
  al cerrar la app.

---

## Flujo

Menú de calculadoras ⇄ pantalla de formulario (instrucciones · campos ·
«Calcular» + resultado · «Volver»). La raíz de la escena es un único contenedor
que siempre muestra **una** pantalla; `Navigator.show(...)` la intercambia.

---

## Descarga (Windows)

En la página de [**Releases**](https://github.com/Guille87/JavaCalcFX/releases)
hay, para cada versión:

- **`JavaCalcFX-X.Y.Z.msi`** — instalador. Crea acceso directo y entrada en el
  menú Inicio; se instala por usuario (no pide permisos de administrador).
- **`JavaCalcFX-X.Y.Z-windows-portable.zip`** — carpeta autocontenida; se
  descomprime y se ejecuta `JavaCalcFX.exe`, sin instalar nada.

Ambos incluyen su propio runtime de Java: **no hace falta tener Java instalado**.

---

## Requisitos

Solo para compilar desde el código (para *usar* la app, ver la sección anterior):

- **JDK 17 o superior** (`maven.compiler.release = 17`).
- **Maven 3.8+**. Las dependencias de JavaFX 21 LTS (`org.openjfx`) se descargan
  desde Maven Central; **no hace falta instalar un SDK de JavaFX aparte**.

---

## Cómo ejecutar

```bash
mvn clean javafx:run
```

Depuración (el JVM queda suspendido hasta que un depurador se conecte a
`localhost:8000`):

```bash
mvn clean javafx:run@debug
```

---

## Cómo empaquetar para Windows

Versión portable (carpeta con `JavaCalcFX.exe` en `target/dist/JavaCalcFX/`):

```bash
mvn -Pdist -DskipTests clean javafx:jlink package
```

Instalador `.msi` (requiere [WiX 3.x](https://github.com/wixtoolset/wix3/releases)
en el `PATH`):

```bash
mvn -Pdist,installer -DskipTests clean javafx:jlink package
```

`javafx:jlink` arma un runtime de Java mínimo en `target/JavaCalcFX` y `jpackage`
lo envuelve. Al empujar una etiqueta `vX.Y.Z`, el workflow
[`release.yml`](../.github/workflows/release.yml) hace ambos en un runner
`windows-latest` y los sube al Release.

---

## Cómo ejecutar los tests

```bash
mvn clean test
```

Una sola clase o un solo método:

```bash
mvn test -Dtest=FormatTest
mvn test -Dtest=FormatTest#whole_number_without_decimals
```

Los métodos de `CalculatorTest` viven en clases `@Nested` (`RightTriangle`,
`CylinderArea`, `LeapYear`, `Factorial`, `Multiples`, `Grades`, …), así que para
apuntar a uno hay que nombrar la clase que lo contiene:

```bash
mvn test -Dtest='CalculatorTest$Factorial#rejects_negatives'
```

El formato del código lo aplica Spotless (`palantir-java-format`). Antes de
commitear:

```bash
mvn spotless:apply
```

La CI ejecuta `mvn spotless:check` (formato) y `mvn compile spotbugs:check`
(análisis estático) y falla ante cualquier problema. Los falsos positivos de
SpotBugs se listan en [`spotbugs-exclude.xml`](../spotbugs-exclude.xml).

Los tests de interfaz (`UiTest`, con TestFX) corren **sin pantalla** mediante
Monocle; no hace falta configurar nada. Para verlos con ventana:

```bash
mvn test -Pheaded -Dtest=UiTest
```

`mvn test` genera además el informe de cobertura de JaCoCo en
`target/site/jacoco/index.html`. La CI publica el HTML como artefacto, comenta la
cobertura en cada *pull request* y actualiza el badge de arriba. Los tests se
ejecutan en la CI con **JDK 17 y 21**.

---

## Arquitectura

El proyecto se organiza en cuatro paquetes: `calc` (dominio puro), `i18n`
(textos traducibles), `ui` (infraestructura de interfaz reutilizable) y el
paquete raíz (la `Application` y su catálogo de pantallas).

- **`calc/`** — toda la aritmética como métodos `static`, **sin ninguna
  dependencia del resto del proyecto** (ni de JavaFX ni de los textos). Cada
  método comprueba sus precondiciones y, ante una entrada inválida, lanza
  `CalculationError` con la *clave* del mensaje y sus argumentos; la interfaz
  (`ui/ErrorMessages`) es quien lo traduce. Devuelve `record`s inmutables
  (`Triangle`, `QuadraticEquation`…). `Conversions` pasa libras/pies/pulgadas/
  centímetros a las unidades del SI para reutilizar la misma lógica (lo usa el
  IMC). Es la capa cubierta por tests unitarios.
- **`i18n/`** — `Messages` lee los ficheros `messages*.properties` (inglés de
  base, español encima) y resuelve claves con sustitución de parámetros vía
  `MessageFormat`; `Language` es el enum del selector. El idioma se elige desde
  el menú y se recuerda entre sesiones (`java.util.prefs`).
- **`ui/`** — piezas pequeñas con una sola responsabilidad:
  - `Navigator` — contenedor raíz (`StackPane` con un único hijo); `show(Node)`
    intercambia la pantalla y antes ejecuta un *hook* (cancelar el cálculo en
    curso).
  - `AsyncCalculations` — dueño del `ExecutorService` de un hilo demonio y de la
    `Task` actual. `run(...)` lanza el trabajo fuera del hilo de JavaFX,
    `cancel()` lo interrumpe y `close()` (desde `Application.stop()`) apaga el
    ejecutor. Solo hay un cálculo a la vez.
  - `FormBuilder` — arma la pantalla de formulario genérica (dentro de un
    `ScrollPane`, con el foco en el primer campo). Tras un cálculo correcto
    ofrece un botón «Copiar» (resultado al portapapeles), registra el cálculo en
    el `History` y, si la pantalla lo aporta, «Mostrar pasos». `showWithModes` es
    una variante con un selector que cambia los campos y el cálculo (lo usa el
    IMC para métrico/imperial).
  - `ErrorMessages` — función pura `Throwable → String` (probada con tests).
  - `Format` — formateo numérico puro y seguro entre hilos, con `Locale.ROOT`
    (punto decimal) para no depender del idioma del sistema (probado con tests).
  - `Input` — único punto de parseo de texto a número (probado con tests).
  - `NumericFilter` — `TextFormatter` entero/decimal por campo (probado con
    tests).
  - `WindowState` — persiste tamaño y posición de la ventana (probado con tests).
  - `Theme` — modo claro/oscuro (clase `dark-theme` en `styles.css`), con la
    preferencia persistida en `java.util.prefs` (probado con tests).
  - `History` — los últimos cálculos (25 por defecto, configurable en la pantalla
    de ajustes; título + resultado + fecha), persistidos
    en un subnodo de `java.util.prefs`; el resultado se recorta a 300 caracteres
    para no desbordar el límite de tamaño de las preferencias, y repetir el mismo
    cálculo solo refresca su hora (probado con tests).
  - `LastCalculator` — guarda en `java.util.prefs` la clave de la última
    calculadora abierta; `CalculatorApp` la reabre al arrancar y la olvida al
    volver al menú (probado con tests).
  - `XSteps` — desarrollo paso a paso, en notación lineal, de la cuadrática,
    Pitágoras, el cilindro, el porcentaje y la regla de tres (plantillas
    deterministas, probadas con tests).
  - `Buttons` — fábrica de botones.
- **`CalculatorApp.java`** — `Application` mínima: conecta las piezas de `ui`,
  carga `styles.css` y los iconos, y define un `xScreen()` + entrada de menú por
  calculadora (cada uno declara título, campos, tipo y función de presentación).

`Calculator.factorial` consulta `Thread.isInterrupted()` para abortar pronto un
cómputo largo ya cancelado.

Los identificadores y comentarios del código están en **inglés**; los textos
visibles salen de `i18n` (inglés de base, español incluido).

---

## Estructura del proyecto

```
JavaCalcFX/
├── pom.xml                     Java 17, JavaFX 21 LTS, JUnit 5, TestFX + Monocle, JaCoCo, Spotless, SpotBugs
├── spotbugs-exclude.xml        falsos positivos de SpotBugs
├── nbactions.xml               acciones «run» / «debug» para NetBeans
├── LICENSE                     MIT
├── CLAUDE.md                   guía para agentes
├── README.md · CONTRIBUTING.md · CHANGELOG.md · ROADMAP.md · TODO.md   inglés (principal)
├── CODE_OF_CONDUCT.md · SECURITY.md   ficheros de comunidad
├── docs/                       *_es.md (docs en español), HISTORY.md / HISTORIAL.md (archivo) y capturas del README
├── .github/                    workflows de CI y release, badges, Dependabot y plantillas de issues
└── src/
    ├── main/
    │   ├── java/
    │   │   ├── module-info.java              requires javafx.controls y java.prefs; exporta los 4 paquetes
    │   │   └── io/guillermoamadodiaz/javacalcfx/
    │   │       ├── CalculatorApp.java           Application + catálogo de pantallas
    │   │       ├── calc/Calculator.java         lógica matemática pura y validada
    │   │       ├── i18n/                        Messages (lector de .properties) y Language
    │   │       └── ui/                          Navigator, AsyncCalculations, FormBuilder,
    │   │                                        ErrorMessages, Format, Input, NumericFilter,
    │   │                                        Buttons, WindowState, Theme, History, LastCalculator
    │   └── resources/io/guillermoamadodiaz/javacalcfx/
    │       ├── styles.css
    │       ├── icons/icon-*.png · icon.ico   (el .ico lo usa jpackage)
    │       └── i18n/messages[_es].properties
    └── test/java/io/guillermoamadodiaz/javacalcfx/
        ├── UiTest.java                         TestFX: navegación y mensajes en pantalla
        ├── calc/CalculatorTest.java            JUnit 5, casos parametrizados y @Nested
        ├── i18n/{Messages,Language}Test.java
        └── ui/{Format,ErrorMessages,Input,NumericFilter,WindowState,Theme,History,
             LastCalculator,{Cylinder,Quadratic,Pythagoras,Proportions}Steps}Test.java
```

---

## Detalles de cada cálculo

**Teorema de Pitágoras.** Usa `Math.hypot` (estable frente a desbordamiento con
catetos grandes) y `Math.atan2` para los ángulos (evita `NaN` cuando un cateto es
0). Además de la hipotenusa devuelve área, perímetro y los dos ángulos agudos.

**Área de un cilindro.** Devuelve el área **total** (superficie lateral más las
dos bases), `2·π·r·(r + h)`. Admite radio o altura iguales a 0.

**Año bisiesto.** Regla gregoriana proléptica: divisible por 4, salvo los
múltiplos de 100 que no lo sean de 400. Rechaza años ≤ 0.

**Factorial.** La entrada se parsea como `int` y se limita a
`MAX_FACTORIAL = 100 000` para no bloquear la aplicación con un cómputo
desbordado; el resultado es un `BigInteger`. El bucle es interrumpible.

**Múltiplo.** Por convención, `0` es múltiplo de cualquier entero y ningún entero
distinto de `0` es múltiplo de `0`; por eso `isMultiple(a, 0)` es `true` solo si
`a == 0` y nunca lanza `ArithmeticException`.

**Aprobado.** Media aritmética de las cinco notas; aprueba con media ≥ 5.

---

## Cómo añadir una calculadora nueva

1. Añade un método puro a `Calculator` con sus precondiciones (lanza
   `CalculationError` con una clave ante una entrada inválida) **y un test**.
2. Añade sus textos (título, instrucciones, campos, resultado,
   `menu.button.<clave>` + `.tooltip` y las claves de error) a
   `messages.properties` y `messages_es.properties`.
3. Crea un método `xScreen()` que llame a `forms.show(...)` con el título, las
   instrucciones, los `prompts`, el `Type` de campo y la función de presentación
   (todo vía `Messages.get(...)`); opcionalmente, una función `steps`.
4. Añade una `MenuEntry("<clave>", this::xScreen)` en la `Category` que
   corresponda de `catalog()`. Si aporta, añade un `ui/XSteps` puro y pásalo como
   argumento `steps`.

---

## Contribución

¡Se aceptan contribuciones! Abre un *issue* o envía un *pull request*. Las
convenciones (formato, textos, mensajes de commit, cómo añadir una calculadora,
cómo publicar una versión) están en [`CONTRIBUTING_es.md`](CONTRIBUTING_es.md);
los cambios de cada versión, en [`CHANGELOG_es.md`](CHANGELOG_es.md). El trabajo
abierto está en [`TODO_es.md`](TODO_es.md) y las ideas a más largo plazo en
[`ROADMAP_es.md`](ROADMAP_es.md).

---

## Licencia y contacto

Publicado bajo la licencia **MIT** (ver [`LICENSE`](../LICENSE)).

Para cualquier pregunta o comentario: **guillermo_amado@hotmail.es**.
