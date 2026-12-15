# Cómo se documenta el proyecto

Esta guía explica qué tipo de documento va en cada lugar y cómo se escribe, para que toda la documentación sea fácil de encontrar y de leer.

## Qué va en cada lugar

```
GLI/
├── README.md                  ← qué es el proyecto, en pocas líneas
├── CONTRIBUTING.md            ← cómo participar y cómo se trabaja
├── LICENSE
└── docs/
    ├── planteamiento.md       ← el problema, los objetivos y el alcance
    ├── arquitectura.md        ← cómo está hecho el sistema: índice de las cinco vistas
    ├── logica/                ← vista lógica: qué hace el sistema y con qué conceptos
    │   └── flujo-de-insumos.md  ← cómo se mueve un insumo en un centro de acopio
    ├── adr/                   ← decisiones de arquitectura
    │   ├── README.md          ← índice de todas las decisiones
    │   ├── plantilla.md
    │   └── 0001-….md
    ├── modelo-de-datos/       ← qué información guarda el sistema
    │   ├── README.md          ← principios, convenciones e índice
    │   ├── esquema.dbml       ← definición exacta de las tablas
    │   └── centro-y-usuarios.md
    ├── diagramas/             ← imágenes de todos los documentos
    ├── guias/                 ← cómo se trabaja en el proyecto
    │   ├── documentacion.md   ← esta guía
    │   └── adr.md             ← cómo escribir un ADR
    └── en/                    ← traducciones al inglés, con su índice y glosario
```

| Tipo de documento | Dónde | Para qué | Cuándo se actualiza |
|---|---|---|---|
| **README** | Raíz del repositorio | Presentar el proyecto a quien llega por primera vez. | Cuando cambia el estado o el enfoque del proyecto. |
| **Guía de contribución** | `CONTRIBUTING.md` | Explicar cómo participar y cómo se trabaja. | Cuando cambia la forma de trabajar. |
| **Planteamiento** | `docs/planteamiento.md` | Explicar el problema, los objetivos, el alcance y las preguntas abiertas. | Al cerrar cada fase del proyecto. |
| **Arquitectura** | `docs/arquitectura.md` | Describir cómo está hecho el sistema, en cinco vistas, y enlazar a los documentos de cada vista, a los ADR y al modelo de datos. No toma decisiones: las resume. | Cada vez que un ADR o un documento de una vista cambia algo de lo que describe. |
| **Documentos de una vista** | `docs/logica/` y, cuando existan, una carpeta por cada vista | Describir en detalle una parte de la arquitectura. Por ejemplo, el [flujo de insumos](../logica/flujo-de-insumos.md), que es la máquina de estados de un insumo y la base del modelo de datos. | Cuando cambia lo que describen; el flujo, después de cada ronda de entrevistas que lo confirme o lo corrija. |
| **Decisiones de arquitectura (ADR)** | `docs/adr/` | Dejar por escrito por qué el sistema está hecho como está. | Una por cada decisión importante. |
| **Modelo de datos** | `docs/modelo-de-datos/` | Describir qué información guarda el sistema, en qué tablas y con qué campos. Un esquema en DBML y un documento que explica cada parte del modelo. | Cada vez que se diseña o cambia una tabla. |
| **Guías** | `docs/guias/` | Explicar normas y procedimientos del proyecto. | Cuando cambia la norma. |
| **Traducciones al inglés** | `docs/en/` | Que organizaciones y colaboradores que no leen español entiendan el proyecto. Solo los documentos principales, con un glosario común. | Cuando cambia el original: en el mismo *pull request* si se puede o, si no, con un *issue* para no olvidarlo. |
| **Tareas, errores e ideas** | *Issues* de GitHub | Saber qué hay que hacer, quién lo hace y en qué estado está. | Continuamente. |
| **Discusión de cada cambio** | *Pull requests* de GitHub | Revisar cada cambio antes de incorporarlo. | En cada cambio. |

Si un documento no encaja en ninguno de estos tipos, conviene proponerlo en un *issue* antes de crearlo.

### Una carpeta por vista

Los documentos que detallan la arquitectura se agrupan según la vista de [arquitectura](../arquitectura.md) a la que pertenecen:

| Carpeta | Vista | Qué va ahí |
|---|---|---|
| `docs/logica/` | Lógica | El flujo de insumos y, más adelante, las reglas del inventario y la clasificación de insumos. |
| `docs/procesos/` | De procesos | El modelo de concurrencia, las máquinas de estados del servidor y la réplica, y la especificación en TLA+. |
| `docs/ux/` | Escenarios | Los principios de diseño, la arquitectura de información y las pantallas. |

- **Una carpeta se crea con su primer documento**, nunca vacía. Hoy solo existe `docs/logica/`.
- La vista física y la de desarrollo se describen por ahora en los ADR, así que no tienen carpeta propia.
- El modelo de datos y los ADR conservan sus carpetas: el modelo de datos es la parte de la vista lógica que se convierte en tablas, y los ADR explican decisiones de todas las vistas.

## Formato

- Todos los documentos se escriben en **Markdown** (`.md`), que GitHub muestra con formato.
- Los nombres de archivo van en minúsculas, con guiones y sin tildes ni eñes: `continuidad-del-servidor-local.md`.
- Los enlaces entre documentos son **relativos**, por ejemplo `[ADR-0001](../adr/0001-modelo-de-despliegue.md)`, para que funcionen tanto en GitHub como en una copia local.

## Estilo de redacción

- **Idioma.** Los documentos se escriben en español. El código y los nombres del modelo de datos (tablas, campos y valores) van en inglés, como se explica en las [convenciones del modelo de datos](../modelo-de-datos/README.md#convenciones). Las contribuciones a proyectos de terceros siguen el idioma y las normas de ese proyecto.
- **Traducciones.** Los documentos principales tienen una traducción al inglés en [`docs/en/`](../en/README.md). El original en español es la referencia: si los dos no coinciden, manda el español. Cada traducción indica arriba la fecha en que se sincronizó con su original, y usa los términos del [glosario](../en/README.md#glossary). Los ADR se traducen cuando pasan a *Aceptado*, porque mientras están propuestos cambian a menudo.
- **Claro y directo.** Frases cortas, una idea por párrafo. El lector debe entender el documento sin haber participado en la discusión.
- **Pensado para cualquiera.** Parte de la documentación la leerán coordinadores de centros de acopio y organizaciones, no solo desarrolladores. Si se usa un término técnico, se explica la primera vez.
- **Siglas.** La primera vez que aparece una sigla se escribe completa: "ADR (*Architecture Decision Record*, registro de decisión de arquitectura)".
- **Términos en otro idioma**, en cursiva: *pull request*, *split-brain*.
- **Fechas** en formato AAAA-MM-DD: 2026-11-24.
- **Tablas** para comparar opciones o resumir datos; **listas** para enumerar; **párrafos** para explicar.
- **Honestidad.** Se incluyen también los inconvenientes y los riesgos, no solo las ventajas.

## Diagramas

Solo se hace un diagrama cuando ayuda a entender algo que el texto no explica bien. Si basta con el texto o con una tabla, no hace falta.

Las tablas del modelo de datos no se dibujan a mano: se definen en el [esquema](../modelo-de-datos/README.md#el-esquema) y se ven como diagrama en dbdiagram.io. Así no hay dos versiones del modelo que puedan dejar de coincidir.

Los diagramas de todos los documentos se guardan juntos:

```
docs/diagramas/
├── despliegue.png        ← las imágenes que se ven en los documentos
├── flujo-de-insumos.png
├── replica.png
├── solicitudes.png
├── en/                   ← las mismas imágenes, en inglés
└── fuentes/              ← lo necesario para editarlas
    ├── build.sh
    ├── estilo.tex
    ├── despliegue.tex
    ├── flujo-de-insumos.tex
    ├── replica.tex
    └── solicitudes.tex
```

- Cada diagrama se hace en LaTeX con TikZ, en un archivo `.tex` dentro de `fuentes/`, con el mismo nombre que su imagen.
- Todos usan el estilo común de `estilo.tex` (colores, tipo de letra e iconos), para que se vean iguales. El azul se usa para los servidores y la red local, el naranja para las réplicas y el gris para lo inactivo o secundario. En los diagramas del flujo de insumos, los colores marcan las zonas del centro: verde para la entrada, azul para el inventario, naranja para la salida y rojo para lo que sale del camino principal.
- **Cada diagrama tiene una sola fuente para los dos idiomas.** Todo texto visible se escribe `\tr{en español}{in English}`, por ejemplo `\tr{Servidor local}{Local server}`, usando los términos del [glosario](../en/README.md#glossary). Así, un cambio en el dibujo llega a las dos versiones a la vez.
- Para generar las imágenes se ejecuta `docs/diagramas/fuentes/build.sh`. Crea dos `.png` por diagrama, uno en `diagramas/` (español) y otro en `diagramas/en/` (inglés), con fondo blanco para que se lean también en el modo oscuro de GitHub. Para generar solo uno: `build.sh replica`. Después de compilar, conviene revisar la versión en inglés, porque un texto más largo puede salirse de su caja.
- En el documento se enlaza el `.png` con una ruta relativa, por ejemplo desde un ADR: `![Descripción del diagrama](../diagramas/nombre.png)`. La descripción entre corchetes es obligatoria, porque es lo que leen los lectores de pantalla.
- Se suben al repositorio los `.tex` y los `.png`. La carpeta `fuentes/build/` se genera al compilar y no se sube.

Para compilar hace falta una distribución de LaTeX con los paquetes `tikz`, `standalone`, `FiraSans` y `fontawesome5` (por ejemplo, TeX Live completo), además de `latexmk` y `pdftoppm` (del paquete Poppler).
