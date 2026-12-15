# GLI documentation in English

**GLI** (*Gestión Logística de Insumos*, Supply Logistics Management) is an open-source inventory system for collection centers in Venezuela. It works without internet, on each center's local network. It is a project of **ITVN** (*Iniciativa Tecnológica Venezolana para la Nación*, Venezuelan Technology Initiative for the Nation).

The project works in Spanish. This folder holds English translations of its main documents, for partners and contributors who don't read Spanish.

## Documents

| Question | Document | Spanish original |
|---|---|---|
| What problem does the project solve? | [Problem statement and proposal](proposal.md) | [planteamiento.md](../planteamiento.md) |
| How is the system built? | [Architecture](architecture.md) | [arquitectura.md](../arquitectura.md) |
| How do supplies move through a collection center? | [Supply flow](supply-flow.md) | [flujo-de-insumos.md](../logica/flujo-de-insumos.md) |
| What information does the system store? | [Data model](data-model/README.md) | [modelo-de-datos/](../modelo-de-datos/README.md) |

## Not translated yet

- **The ADRs** (*Architecture Decision Records*). All of them are still in *Proposed* status and change often. Each one will be translated when it is accepted. Meanwhile, the [architecture](architecture.md) document summarizes them and links to each one.
- **The guides** in `docs/guias/`. They are written for the team, which works in Spanish.

The diagrams are translated too. Each one has a single source for both languages, and its English image is in [`docs/diagramas/en/`](../diagramas/en/).

## How the translations are kept

- **The Spanish version is the reference.** If a translation and its original differ, the Spanish one is correct.
- **Each translation says when it was last synced** with its original, at the top of the page. A translation with an old date may be behind.
- **When an original changes**, its translation is updated in the same pull request if possible. If not, an issue is opened so it is not forgotten.
- **The same Spanish term is always translated the same way**, following the glossary below.

## Glossary

| Spanish | English | Meaning |
|---|---|---|
| centro de acopio | collection center | A place, usually set up by volunteers, where donated supplies are received, sorted and stored before being sent to the affected areas. |
| insumo | supply | Anything the center receives and distributes: food, water, hygiene products, medicine, clothing… |
| voluntario, coordinador | volunteer, coordinator | The two user roles. |
| servidor local | local server | The center's computer, which runs GLI and serves the web interface to the volunteers' phones. |
| réplica | replica | A second device that keeps an up-to-date copy of the inventory, ready to take over. |
| turno (del servidor) | term | A number that goes up every time the server changes, as in the Raft protocol. It is not a work shift. |
| jornada | shift | A volunteer's working day. A session lasts at most one shift. |
| relevo | takeover | The replica becoming the server when the computer fails. |
| cambio planificado | planned switchover | A server change announced in advance, for example when the battery is running out. |
| registro de cambios | change log | The numbered list of every change, copied to the replica. |
| Pendiente de enviar | waiting to be sent | A record that stays on the phone until the server confirms it. |
| pendiente de revisar | pending review | A record that a coordinator must check before it counts. |
| comprometer, comprometido | reserve, reserved | Setting supplies aside for a request while they are still in the center. |
| merma | unsuitable goods | Supplies received that the center cannot use, handed to another organization. |
| baja | write-off | Supplies lost, damaged, expired or stolen. |
| solicitud | request | An order for supplies from a shelter, an affected area or another center. |
