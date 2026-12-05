# Arquitectura del sistema de inventario

Este documento describe cómo está hecho el sistema de inventario de los centros de acopio, la primera etapa del proyecto ([planteamiento](planteamiento.md), sección 5.3). Es el punto de entrada a la documentación técnica: resume cada parte y enlaza a los documentos que la detallan.

**Este documento explica cómo es el sistema. Los [ADR](adr/README.md) (*Architecture Decision Records*, registros de decisión de arquitectura) explican por qué es así.** Si los dos no coinciden, manda el ADR y se corrige este documento.

> **Estado:** todo lo que se describe aquí está **propuesto**. Todavía no hay código, y las decisiones se confirmarán con las entrevistas a centros de acopio y con prototipos.

## Cómo está organizado

Un sistema no se puede describir con un solo diagrama, porque cada pregunta pide mirarlo de una forma distinta. Por eso este documento sigue el **modelo de vistas 4+1** de Philippe Kruchten: cuatro vistas, cada una para un tipo de pregunta, y una quinta, los escenarios, que las recorre todas para comprobar que encajan.

| Vista | Pregunta que responde | Se detalla en |
|---|---|---|
| [1. Lógica](#1-vista-lógica) | ¿Qué hace el sistema y con qué conceptos trabaja? | [Flujo de insumos](logica/flujo-de-insumos.md), [modelo de datos](modelo-de-datos/README.md) |
| [2. De procesos](#2-vista-de-procesos) | ¿Qué ocurre a la vez y qué pasa cuando algo falla? | [ADR-0002](adr/0002-continuidad-del-servidor-local.md), [ADR-0004](adr/0004-red-local-del-centro.md) |
| [3. De desarrollo](#3-vista-de-desarrollo) | ¿Cómo se organiza, se numera y se publica el software? | [ADR-0005](adr/0005-distribucion-y-actualizacion.md) |
| [4. Física](#4-vista-física) | ¿En qué equipos funciona cada parte y cómo se conectan? | [ADR-0001](adr/0001-modelo-de-despliegue.md), [ADR-0004](adr/0004-red-local-del-centro.md) |
| [5. Escenarios](#5-escenarios) | ¿Qué pasa en situaciones concretas, y responden bien las cuatro vistas? | Todos los anteriores |

Los documentos que detallan una vista van en una carpeta con su nombre, como [`logica/`](logica/flujo-de-insumos.md). Cada carpeta se crea cuando la vista tiene su primer documento ([cómo se documenta](guias/documentacion.md#una-carpeta-por-vista)).

## Áreas críticas del diseño

Las vistas dicen cómo se mira el sistema. Las áreas críticas dicen **dónde puede salir mal**: son los temas cuyas decisiones son difíciles de cambiar cuando ya hay datos y centros funcionando, y por eso merecen un análisis a fondo. Cada decisión de arquitectura pertenece a una o más de estas áreas.

| Área | Qué la hace crítica | Dónde se trabaja |
|---|---|---|
| **1. Continuidad y concurrencia** | Que nada se pierda ni se duplique cuando algo falla: se apaga el servidor, la réplica toma el relevo, los teléfonos pierden la señal, se corta la luz o se llena el Wi-Fi. Todo en equipos viejos. | [Procesos](#2-vista-de-procesos), [física](#4-vista-física) · ADR-0001, 0002 y 0004 · TLA+ |
| **2. Experiencia de uso** | Que un voluntario sin experiencia anote bien y rápido: de pie, con las manos ocupadas, con sol o ruido, y que aprenda en minutos. | [Escenarios](#5-escenarios) · ADR pendiente |
| **3. Clasificación de insumos y modelo de datos** | Qué **es** un insumo: categorías, nombres, unidades, lotes y vencimientos. | [Lógica](#1-vista-lógica) · ADR pendiente · [modelo de datos](modelo-de-datos/README.md) |
| **4. Flujo y reglas del inventario** | Qué le **pasa** a un insumo: estados, movimientos, conteos y correcciones. Aquí vive la rendición de cuentas: quién anotó qué, y una corrección es un movimiento nuevo, no una edición. | [Lógica](#1-vista-lógica) · ADR pendiente · [flujo de insumos](logica/flujo-de-insumos.md) |
| **5. Distribución y actualización** | Cómo llega GLI a cada centro y cómo se actualiza sin internet y sin romper los datos que ya existen. | [Desarrollo](#3-vista-de-desarrollo) · ADR-0005 |
| **6. Seguridad y protección de datos** | Quién puede ver y cambiar qué, el cifrado entre el servidor y la réplica, la privacidad de las personas atendidas y que el registro no se pueda falsificar. | Todas las vistas · ADR-0003 y 0004 |
| **7. Interoperabilidad** | Cómo **salen** los datos del centro: un formato abierto y documentado, informes para donantes y organizaciones y, más adelante, la conexión con un sistema central sin depender de él. | [Lógica](#1-vista-lógica) · ADR pendiente |

**Cómo se relacionan.** El núcleo son las áreas 3, 4 y 7: los datos nacen con una clasificación, cambian siguiendo reglas y salen en un formato abierto, así que una decisión en la 3, como las unidades, se nota en los conteos de la 4 y en lo que entienden otros sistemas en la 7. La 2 es por donde entra todo: si anotar es incómodo, los datos salen mal por bien diseñadas que estén la 3 y la 4. La 1 y la 5 sostienen el núcleo: la 1 cuida los datos mientras el sistema funciona y la 5 cuando cambia de versión, y se cruzan al actualizar durante un cambio de servidor ([escenario 7](#5-escenarios)). La 6 atraviesa a todas, porque cada una tiene su propia pregunta de seguridad.

## 1. Vista lógica

*¿Qué hace el sistema y con qué conceptos trabaja?*

El sistema lleva el inventario de **un** centro de acopio: qué entra, qué hay, qué sale y quién hizo cada cosa.

![Flujo de un insumo en el centro de acopio: entra desde el donante, se revisa, se guarda, se aparta para una solicitud, se empaca y sale hacia un destino; lo que no sirve pasa a merma y se redistribuye](diagramas/flujo-de-insumos.png)

- **El flujo de un insumo es una máquina de estados.** Un insumo entra, se clasifica, se guarda, se aparta para una solicitud, se empaca y sale. Cada paso es una acción que lo lleva de un estado a otro. Se describe en el [flujo de insumos](logica/flujo-de-insumos.md).
- **El inventario son movimientos.** Cada acción del flujo queda registrada como un movimiento, con su cantidad, su unidad, quién la hizo y cuándo. Las existencias se calculan sumando los movimientos, en lugar de guardarse como un número que se sobrescribe. *Pendiente de decidir en el ADR del modelo de inventario.*
- **Las solicitudes son información, no insumos.** Un pedido no mueve nada por sí solo: provoca acciones dentro del centro, y tiene su propia máquina de estados.

| Concepto | Qué es | Estado |
|---|---|---|
| Centro | La instalación del sistema. Hay uno por instalación. | [Diseñado](modelo-de-datos/centro-y-usuarios.md) |
| Usuario | Voluntario o coordinador del centro. | [Diseñado](modelo-de-datos/centro-y-usuarios.md) |
| Insumo y categoría | Qué es cada cosa y cómo se clasifica: alimentos, agua, higiene, medicinas… | Pendiente: clasificación de insumos |
| Ubicación, caja | Dónde está y en qué va empacado. | Pendiente |
| Movimiento | Cada acción del flujo, con su cantidad. | Pendiente |
| Solicitud | Un pedido de insumos y su respuesta. | Pendiente |
| Registro de cambios | La lista numerada de todo lo que cambió, que se copia a la réplica. | Propuesto en el [ADR-0002](adr/0002-continuidad-del-servidor-local.md) |

**La clasificación de insumos** decide qué categorías, nombres y unidades usan todos los centros. Es lo que permitirá comparar y sumar el inventario de muchos centros, en un sistema central o en cualquier otro que reciba sus datos, y es difícil de cambiar cuando ya hay datos. Se decidirá en su propio ADR, a partir de las entrevistas. Las categorías también cambiarán con el tiempo, así que la lista necesitará su propia versión (ver la [vista de desarrollo](#3-vista-de-desarrollo)).

## 2. Vista de procesos

*¿Qué ocurre a la vez y qué pasa cuando algo falla?*

Es la vista más delicada del sistema, porque los fallos son parte del funcionamiento normal de un centro: cortes de luz, equipos sin batería, Wi-Fi que no llega a todos los rincones.

![Réplica con cambio manual: funcionamiento normal, fallo de la computadora y regreso de la computadora como réplica](diagramas/replica.png)

**Qué ocurre a la vez:**

- **Varios voluntarios registran al mismo tiempo**, cada uno desde el navegador de su teléfono, sobre el mismo servidor. Como todos escriben en el mismo sitio, no hay conflictos entre dispositivos ([ADR-0001](adr/0001-modelo-de-despliegue.md)).
- **El servidor copia cada cambio a la réplica**, en orden, por la red local ([ADR-0002](adr/0002-continuidad-del-servidor-local.md)).
- **Un teléfono fuera de alcance guarda sus registros** como «Pendiente de enviar» y los envía cuando vuelve la señal ([ADR-0004](adr/0004-red-local-del-centro.md)).

**Mecanismos:**

| Mecanismo | Para qué sirve | Dónde |
|---|---|---|
| **Registro de cambios numerado** | Copiar a la réplica, en orden, todo lo que cambia. Más adelante, también servirá para enviar los datos a un sistema central. | ADR-0002 |
| **Turnos** | Que un servidor antiguo sepa que ya no lo es. Cada cambio de servidor o restauración sube el turno, y nunca hay dos dispositivos con el mismo. | ADR-0002 |
| **Confirmación con la réplica** | No confirmar un registro hasta que la réplica lo tiene, salvo que la réplica no responda en unos 2 segundos («Sin réplica»). | ADR-0002, ADR-0004 |
| **Cambio manual de servidor** | Una persona decide el cambio, porque solo una persona puede comprobar si la computadora está apagada o si solo falló el Wi-Fi. | ADR-0002 |
| **Cambio planificado** | Si el fallo se ve venir, como una batería que se acaba, el servidor avisa, los teléfonos envían sus pendientes y la réplica termina de copiar antes del cambio, así que no queda nada por revisar. | ADR-0002, ADR-0004 |
| **Registros pendientes de revisar** | Lo que registró un servidor antiguo sin llegar a copiarlo no se descarta: lo revisa el coordinador. | ADR-0002 |
| **Identificador único por registro** | Si un registro llega dos veces, el servidor no lo duplica. | ADR-0004 |
| **Dos horas por registro** | La del teléfono y la del servidor, porque el reloj del teléfono puede estar mal. | ADR-0004 |
| **Los registros tardíos se aceptan** | Reflejan algo que ya pasó. Si dejan existencias negativas, se marcan para revisar. | ADR-0004 |

**Garantías.** El protocolo de la réplica debe cumplir, en cualquier combinación de fallos, las garantías del [ADR-0002](adr/0002-continuidad-del-servidor-local.md#garantías-del-protocolo): nunca hay dos dispositivos con el mismo turno, un registro confirmado solo se pierde en los dos casos que el ADR enumera, y un servidor antiguo termina como réplica con los mismos datos.

**Cómo se comprueba.** Con pruebas que simulan fallos (apagados, cortes de red, restauraciones y regresos en cualquier orden). Además, está previsto especificar el protocolo en **TLA+**, un lenguaje para describir sistemas concurrentes con precisión matemática, y comprobar las garantías con su verificador de modelos (TLC), que recorre todas las combinaciones de fallos de un modelo pequeño. Las pruebas muestran que un caso funciona; el modelo muestra que no hay ninguna combinación que rompa una garantía.

**El sistema central es otro proyecto.** Dentro del centro hay un solo servidor a la vez; entre centros habrá muchos centros que se conectan de vez en cuando, envían su registro de cambios y nunca reciben órdenes del sistema central. A GLI le toca el formato con que exporta o envía sus datos, que se diseñará en su propio ADR. En los ADR, «segunda etapa» se refiere a esa conexión.

## 3. Vista de desarrollo

*¿Cómo se organiza, se numera y se publica el software?*

- **Una sola aplicación con varios papeles.** La misma aplicación funciona como servidor, como réplica o, desde el navegador, como cliente. El servidor sirve la interfaz web a los teléfonos, así que **los voluntarios nunca instalan ni actualizan nada** ([ADR-0001](adr/0001-modelo-de-despliegue.md)).
- **La tecnología concreta está pendiente** (por ejemplo, Tauri o Electron). Se decidirá en el ADR de tecnología, que debe respetar lo que piden los ADR anteriores: servidor local integrado, funcionamiento en equipos modestos y actualizaciones firmadas.
- **Dónde vivirá el código** se decidirá al empezar a programar: en este repositorio o en uno aparte.

**Versiones.** La aplicación lleva tres números ([ADR-0005](adr/0005-distribucion-y-actualizacion.md)):

| Número | Qué protege | Regla |
|---|---|---|
| **Versión de la aplicación** (`MAYOR.MENOR.PARCHE`) | Que el centro sepa qué tiene instalado y si es compatible | Versionado semántico. La versión mayor cambia cuando se rompe la compatibilidad. |
| **Versión del formato de los datos** | Que una versión nueva sepa leer los datos de una anterior | Cada cambio en la base de datos es una migración numerada. Se convierte hacia delante, nunca hacia atrás. |
| **Versión del protocolo de la réplica** | Que el servidor y la réplica se entiendan | La comparan al conectarse. Primero se actualiza la réplica y después el servidor. |

Cuando exista la clasificación de insumos, **la lista de categorías también necesitará su propia versión**, para que el sistema central pueda unir datos de centros que usen listas distintas.

**Publicación.** Cada versión sale de una etiqueta en Git. GitHub Actions compila, firma y publica los instaladores en GitHub Releases, y la web de la ITVN muestra la página de descargas. Un centro sin internet puede actualizar desde un archivo, y la aplicación comprueba la firma igual.

**Documentación.** Los diagramas son texto (LaTeX con TikZ) y se guardan en el repositorio junto a los documentos ([cómo se documenta](guias/documentacion.md)). Se cambian en el mismo *pull request* que el documento o el ADR que los cambia.

## 4. Vista física

*¿En qué equipos funciona cada parte y cómo se conectan?*

![Modelo de despliegue: la computadora del centro de acopio funciona como servidor local y los voluntarios se conectan a ella por la red local, sin internet](diagramas/despliegue.png)

| Equipo | Papel | Qué tiene instalado | Qué guarda |
|---|---|---|---|
| **Computadora del centro** | Servidor | La aplicación | Todo el inventario, en un solo archivo |
| **Tablet, teléfono Android o segunda computadora del coordinador** | Réplica (opcional) | La aplicación | Una copia al día del inventario, cifrada |
| **Teléfonos de los voluntarios** | Clientes | Nada: usan el navegador | Solo los registros pendientes de enviar |

**La red** ([ADR-0004](adr/0004-red-local-del-centro.md)):

- **La computadora crea el Wi-Fi**, en la banda de 2,4 GHz, que llega más lejos. Si hay más voluntarios de los que admite, un teléfono crea la red y la computadora se conecta a él.
- **Los voluntarios se conectan con dos códigos QR**: uno para unirse al Wi-Fi y otro con la dirección del sistema.
- **Si la computadora falla**, la réplica crea una red con el mismo nombre y la misma contraseña, y los teléfonos se reconectan solos.
- **Protección de la conexión:** los navegadores usan HTTP dentro de un Wi-Fi con contraseña. La conexión entre el servidor y la réplica va cifrada, porque la réplica guarda el inventario completo y las claves de los usuarios.

**Sin internet.** Nada de lo anterior necesita internet. Cuando haya conexión, la aplicación buscará actualizaciones y, si el centro lo decide, enviará sus datos a un sistema central.

## 5. Escenarios

*¿Qué pasa en situaciones concretas?*

Cada escenario recorre varias vistas. Sirven para comprobar que las decisiones encajan entre sí, y para encontrar huecos que no aparecen al leer cada ADR por separado.

| # | Escenario | Vistas | Cómo se resuelve | Estado |
|---|---|---|---|---|
| 1 | **Llega una donación y se registra** | Lógica, física | Un voluntario la registra desde su teléfono (`A1`); se revisa y se guarda (`A2`) o pasa a merma (`A3`). | Flujo por confirmar en entrevistas |
| 2 | **Un voluntario registra donde no llega el Wi-Fi** | Procesos, física | El registro queda «Pendiente de enviar» en el teléfono y se envía al volver la señal, sin duplicarse. | [ADR-0004](adr/0004-red-local-del-centro.md) |
| 3 | **Se apaga la computadora en pleno trabajo** | Procesos, física | El coordinador convierte la réplica en servidor; la réplica crea la red y los teléfonos se reconectan. | [ADR-0002](adr/0002-continuidad-del-servidor-local.md) |
| 4 | **El coordinador convierte la réplica en servidor, pero la computadora seguía encendida** (solo falló el Wi-Fi) | Procesos | Al reconectarse, la computadora ve un turno mayor, deja de aceptar registros y lo que registró pasa a «pendientes de revisar». | ADR-0002 |
| 5 | **Se daña la computadora y no había réplica** | Física, procesos | Se recupera el archivo del disco, se restaura una copia de seguridad o se hace un conteo inicial. Al restaurar, el turno sube. | ADR-0002 |
| 6 | **Sale una versión nueva y el centro no tiene internet** | Desarrollo, física | Se actualiza desde un archivo; la aplicación comprueba la firma y hace una copia antes de migrar los datos. | [ADR-0005](adr/0005-distribucion-y-actualizacion.md) |
| 7 | **Se actualiza la réplica y la computadora falla antes de actualizarse** | Desarrollo, procesos | La réplica, con la versión nueva, pasa a ser servidor. La computadora vuelve con la versión vieja, que no entiende el protocolo nuevo: no puede ser réplica ni entregar sus registros pendientes. | **Pendiente** (pregunta abierta del ADR-0005) |
| 8 | **Un voluntario deja el centro** | Lógica | Un coordinador desactiva su cuenta; sus acciones pasadas siguen a su nombre. | [ADR-0003](adr/0003-usuarios-y-acceso.md) |
| 9 | **Llega una solicitud y solo alcanza para una parte** | Lógica | Se compromete lo que hay (`A5`), se envía (`S3`) y el resto queda pendiente. | Flujo por confirmar en entrevistas |
| 10 | **El centro cierra** | Lógica, física | Qué pasa con lo que sobra y con los datos. | **Pendiente** |

## Lo que falta

| Tema | Área | Vista | Cómo se resolverá |
|---|---|---|---|
| Clasificación de insumos | 3 | Lógica | ADR propio, a partir de las entrevistas |
| Modelo de inventario: productos, ubicaciones, cajas y movimientos | 3, 4 | Lógica | ADR y [modelo de datos](modelo-de-datos/README.md), cuando se confirme el flujo |
| Tecnología de la aplicación | 5 | Desarrollo | ADR de tecnología, con prototipo |
| Actualización durante un cambio de servidor (escenario 7) | 1, 5 | Desarrollo, procesos | Ampliar el ADR-0005 |
| Especificación en TLA+ del protocolo de la réplica | 1 | Procesos | Modelo con sus resultados enlazado desde el ADR-0002 |
| Experiencia de uso: pantallas, tiempos y pruebas con voluntarios | 2 | Escenarios | Documentación propia, a partir de las entrevistas |
| Formato para exportar y enviar los datos del centro | 7 | Lógica | ADR propio, antes de conectar con un sistema central |
| Seguimiento del transporte | Todas | Todas | A mediano plazo, si la fase inicial funciona bien |

## Referencias

- Philippe Kruchten, «[The 4+1 View Model of Architecture](https://www.cs.ubc.ca/~gregor/teaching/papers/4+1view-architecture.pdf)», *IEEE Software* 12(6), 1995. El modelo de vistas que sigue este documento.
- ISO/IEC/IEEE 42010, *Architecture description*. El estándar que define cómo se describe una arquitectura con vistas.
- [Leslie Lamport, *The TLA+ Home Page*](https://lamport.azurewebsites.net/tla/tla.html). El lenguaje previsto para especificar el protocolo de la réplica.
