# Flujo de los insumos en un centro de acopio

Este documento describe cómo se mueve un insumo dentro de un centro de acopio, desde que llega hasta que sale. Lo describe como una **máquina de estados**: los *estados* en los que puede estar un insumo y las *acciones* que lo llevan de uno a otro.

Es la base del sistema de inventario. Cada acción del flujo será un **movimiento** registrado en el inventario, y el [modelo de datos](../modelo-de-datos/README.md) se diseñará a partir de él. En la [arquitectura](../arquitectura.md) forma parte de la vista lógica.

> **El flujo es una hipótesis.** Está construido con las primeras entrevistas a voluntarios de centros de acopio y con el estudio de otros sistemas de logística humanitaria, como Sahana Eden y Boxtribute. Cada entrevista lo confirma, lo corrige o lo amplía. Si una entrevista contradice el diagrama, se cambia el diagrama.

![Flujo de un insumo en el centro de acopio: entra desde el donante, se revisa, se guarda, se aparta para una solicitud, se empaca y sale hacia un destino; lo que no sirve pasa a merma y se redistribuye a otra organización](../diagramas/flujo-de-insumos.png)

## Cómo leer el diagrama

Cada elemento tiene un código:

| Prefijo | Tipo | Qué es |
|---|---|---|
| `E` | Estado | Dónde o cómo está un insumo: recibido, en almacén, despachado… |
| `A` | Acción | Lo que alguien hace y mueve un insumo de un estado a otro. Cada acción es un movimiento del inventario. |
| `X` | Actor externo | Quien está fuera del centro: donante, solicitante, destino… |
| `S` | Solicitud | Los estados de un pedido de insumos, que tiene su [propia máquina](#solicitudes). |

El centro tiene tres zonas: **entrada** (verde), **centro** o inventario (azul) y **salida** (naranja). Lo que no sigue el camino principal está en rojo.

**Un mismo lote puede estar repartido entre varios estados.** De 100 kg de arroz, 60 pueden estar en almacén, 30 comprometidos y 10 despachados. Por eso el inventario no guarda «el estado del lote», sino las cantidades que pasaron por cada acción. Las existencias de cada estado se calculan sumando esos movimientos.

## Estados

| Código | Estado | Zona | Qué significa | Validación |
|---|---|---|---|---|
| `E1` | Recibido | Entrada | Llegó, pero todavía nadie lo ha revisado. | Hipótesis |
| `E7` | Merma | Entrada | Se recibió pero no sirve para el objetivo del centro. Espera a ser entregado a otra organización. | Visto |
| `E8` | Redistribuido | Entrada | La merma ya salió hacia otra organización. Estado final. | Visto |
| `E2` | En almacén | Centro | Apto, guardado y disponible. | Hipótesis |
| `E3` | Comprometido | Centro | Apartado para responder a una solicitud, pero todavía en el centro. | Hipótesis |
| `E4` | Preparado | Centro | Empacado en cajas, bolsas o kits y listo para salir. | Visto |
| `E9` | Baja | Centro | Perdido, dañado, vencido o robado. Ya no cuenta como existencia. Estado final. | Hipótesis |
| `E5` | Despachado | Salida | Salió del centro y va en camino. | Hipótesis |
| `E6` | Entregado | Salida | Llegó a su destino. Para el centro, ya salió. Estado final. | Hipótesis |
| `E10` | Entregado a personas | Salida | Lo recibió directamente la gente en el centro. Estado final. | Por validar |

## Acciones

| Código | Acción | Del estado al estado | Qué es | Validación |
|---|---|---|---|---|
| `A1` | Recibir | `X1` → `E1` | El insumo llega y alguien lo registra. | Hipótesis |
| `A2` | Clasificar: apto | `E1` → `E2` | Se revisa, se decide que sirve y se guarda. | Visto |
| `A3` | Clasificar: no apto | `E1` → `E7` | Se decide que no sirve para el objetivo del centro. | Visto |
| `A4` | Redistribuir | `E7` → `E8` | La merma se entrega a otra organización. | Visto |
| `A5` | Comprometer | `E2` → `E3` | Se aparta una cantidad para una solicitud. | Visto |
| `A6` | Liberar | `E3` → `E2` | Lo comprometido vuelve a estar disponible. | Hipótesis |
| `A7` | Empacar | `E2` o `E3` → `E4` | Se arman las cajas o kits que van a salir. | Visto |
| `A8` | Despachar | `E4` → `E5` | La carga sale del centro hacia un destino. | Hipótesis |
| `A9` | Confirmar entrega | `E5` → `E6` | Alguien en el destino confirma que llegó. | Hipótesis |
| `A10` | Dar de baja | `E2` → `E9` | Se registra que algo guardado se perdió, se dañó, se venció o desapareció. | Hipótesis |
| `A11` | Devolver | `E5` → `E2` | Algo que salió regresa al centro. | Por validar |
| `A12` | Desarmar | `E4` → `E2` | Una caja ya armada se abre y su contenido vuelve al almacén. | Por validar |
| `A13` | Reclasificar | `E2` → `E7` | Algo que ya estaba guardado pasa a ser merma. | Por validar |
| `A14` | Entregar a personas | `E4` o `E2` → `E10` | El centro entrega directamente a la gente, sin despacho de por medio. | Por validar |

En la columna *Validación*:

- **Visto:** lo contó al menos una persona entrevistada.
- **Hipótesis:** es razonable suponerlo, pero nadie lo ha confirmado todavía.
- **Por validar:** sospechamos que ocurre, pero nadie lo ha mencionado. En el diagrama son las flechas discontinuas.

Un elemento se considera **confirmado** cuando lo cuentan al menos tres centros distintos, o dos si alguno lo mostró con un documento.

## Actores externos

| Código | Actor | Qué hace |
|---|---|---|
| `X1` | Donante | Entrega insumos al centro: personas, empresas, iglesias, otros centros. |
| `X2` | Solicitante | Pide insumos: un refugio, una zona afectada, otro centro, alguien que coordina un directorio. |
| `X3` | Destino | Recibe lo despachado: zona afectada, refugio u organización. |
| `X4` | Organización receptora | Recibe la merma: iglesias y fundaciones que pueden aprovecharla. |
| `X5` | Personas | Reciben directamente en el centro: afectados, vecinos, familias. El sistema no registra sus datos personales ([planteamiento](../planteamiento.md), sección 6). |

## Solicitudes

Una solicitud no mueve insumos por sí sola. Es información que llega de fuera y provoca acciones dentro del centro: comprometer (`A5`), empacar (`A7`) y despachar (`A8`). Por eso tiene su propia máquina de estados.

![Estados de una solicitud: recibida, respondida con un compromiso, parcialmente atendida y atendida; desde cualquiera de los tres primeros puede cancelarse o vencer](../diagramas/solicitudes.png)

| Código | Estado | Qué significa |
|---|---|---|
| `S1` | Recibida | Llegó el pedido y alguien lo vio. |
| `S2` | Respondida | El centro respondió con lo que puede enviar («tengo esto») y lo comprometió. |
| `S3` | Parcialmente atendida | Se envió una parte y falta el resto. |
| `S4` | Atendida | Se envió todo lo comprometido. Estado final. |
| `S5` | Cancelada o vencida | Se canceló o pasó el tiempo sin atenderla. Estado final. |

## Lo que todavía no se sabe

- **El orden entre comprometer y empacar.** ¿Se arman las cajas antes de saber a dónde van (`E2` → `E4`) o después de comprometerlas (`E3` → `E4`)? Por eso hay dos flechas `A7`.
- **Los pasos por validar:** si existen devoluciones (`A11`), cajas que se desarman (`A12`) e insumos guardados que pasan a merma al vencerse (`A13`).
- **Si la merma pasa por el almacén** o sale directo desde la recepción.
- **Si el centro entrega directo a personas** (`A14`), y si lo hace con bolsas ya armadas (desde `E4`) o sacando de los estantes (desde `E2`).
- **Si las medicinas siguen un flujo propio**, con lote, vencimiento y una persona responsable.

## Lo que afecta a todo el flujo

Hay condiciones que no son un paso del flujo, pero lo afectan entero:

| Código | Tema | Dónde se trata |
|---|---|---|
| `T1` | Personas y roles: quién hace cada acción y quién decide | [ADR-0003: Usuarios y acceso](../adr/0003-usuarios-y-acceso.md) |
| `T2` | Registro e información: cómo se anota cada movimiento | [Arquitectura](../arquitectura.md), vista de procesos |
| `T3` | Infraestructura: electricidad, red y dispositivos | [ADR-0001](../adr/0001-modelo-de-despliegue.md) y [ADR-0004](../adr/0004-red-local-del-centro.md) |
| `T4` | Ciclo de vida del centro: cómo abre, cuánto dura y cómo cierra | Pendiente |
| `T5` | Insumos especiales: medicinas, alimentos perecederos, ropa | Pendiente: clasificación de insumos |

## Relación con el modelo de datos

- **Cada acción será un tipo de movimiento** del inventario, con su cantidad, su unidad, quién la hizo y cuándo.
- **Las existencias se calculan** sumando los movimientos, en lugar de guardarse como un número que se sobrescribe. Así encaja con el registro de cambios del [ADR-0002](../adr/0002-continuidad-del-servidor-local.md) y con los registros que llegan tarde del [ADR-0004](../adr/0004-red-local-del-centro.md). La decisión se tomará en el ADR del modelo de inventario.
- **Las tablas de productos, ubicaciones, cajas y movimientos** se diseñarán cuando las entrevistas confirmen el flujo ([pendiente de diseñar](../modelo-de-datos/README.md#pendiente-de-diseñar)).
