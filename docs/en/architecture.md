# Architecture of the inventory system

*Translation of [arquitectura.md](../arquitectura.md), last synced on 2026-12-15. The Spanish version is the reference: if they differ, the Spanish one is correct. The ADRs it links to are in Spanish.*

This document describes how the inventory system for collection centers is built, the first stage of the project ([proposal](proposal.md), section 5.3). It is the entry point to the technical documentation: it summarizes each part and links to the documents that cover it in detail.

**This document explains what the system is like. The [ADRs](../adr/README.md) (*Architecture Decision Records*) explain why it is that way.** If the two disagree, the ADR is right and this document gets corrected.

> **Status:** everything described here is **proposed**. There is no code yet, and the decisions will be confirmed through interviews with collection centers and through prototypes.

## How it is organized

A system cannot be described with a single diagram, because each question needs a different way of looking at it. That is why this document follows Philippe Kruchten's **4+1 view model**: four views, each for one kind of question, and a fifth, the scenarios, which walks through all of them to check that they fit together.

| View | Question it answers | Detailed in |
|---|---|---|
| [1. Logical](#1-logical-view) | What does the system do, and with which concepts? | [Supply flow](supply-flow.md), [data model](data-model/README.md) |
| [2. Process](#2-process-view) | What happens at the same time, and what happens when something fails? | [ADR-0002](../adr/0002-continuidad-del-servidor-local.md), [ADR-0004](../adr/0004-red-local-del-centro.md) |
| [3. Development](#3-development-view) | How is the software organized, versioned and released? | [ADR-0005](../adr/0005-distribucion-y-actualizacion.md) |
| [4. Physical](#4-physical-view) | On which devices does each part run, and how are they connected? | [ADR-0001](../adr/0001-modelo-de-despliegue.md), [ADR-0004](../adr/0004-red-local-del-centro.md) |
| [5. Scenarios](#5-scenarios) | What happens in concrete situations, and do the four views hold up? | All of the above |

The documents that detail a view go in a folder named after it, such as [`logica/`](../logica/flujo-de-insumos.md). Each folder is created when the view gets its first document ([how the project is documented](../guias/documentacion.md#una-carpeta-por-vista), in Spanish).

## Critical design areas

The views say how the system is looked at. The critical areas say **where it can go wrong**: they are the topics whose decisions are hard to change once there is data and centers are running, and so they deserve a thorough analysis. Every architecture decision belongs to one or more of these areas.

| Area | What makes it critical | Where it is worked on |
|---|---|---|
| **1. Continuity and concurrency** | Nothing is lost or duplicated when something fails: the server shuts down, the replica takes over, phones lose signal, the power goes out or the Wi-Fi fills up. All on old devices. | [Process](#2-process-view), [physical](#4-physical-view) · ADR-0001, 0002 and 0004 · TLA+ |
| **2. User experience** | A volunteer with no experience records things correctly and quickly: standing up, hands full, in the sun or in the noise, and learns it in minutes. | [Scenarios](#5-scenarios) · ADR pending |
| **3. Supply classification and data model** | What a supply **is**: categories, names, units, batches and expiry dates. | [Logical](#1-logical-view) · ADR pending · [data model](data-model/README.md) |
| **4. Inventory flow and rules** | What **happens** to a supply: states, movements, counts and corrections. This is where accountability lives: who recorded what, and a correction is a new movement, not an edit. | [Logical](#1-logical-view) · ADR pending · [supply flow](supply-flow.md) |
| **5. Distribution and updates** | How GLI reaches each center and how it is updated without internet and without breaking existing data. | [Development](#3-development-view) · ADR-0005 |
| **6. Security and data protection** | Who can see and change what, encryption between the server and the replica, the privacy of the people served, and a record that cannot be forged. | All views · ADR-0003 and 0004 |
| **7. Interoperability** | How data **leaves** the center: an open, documented format, reports for donors and organizations and, later, the connection to a central system without depending on it. | [Logical](#1-logical-view) · ADR pending |

**How they relate.** The core is areas 3, 4 and 7: data is born with a classification, changes following rules and leaves in an open format, so a decision in area 3, such as units, shows up in the counts of area 4 and in what other systems understand in area 7. Area 2 is where everything comes in: if recording is awkward, the data comes out wrong no matter how well areas 3 and 4 are designed. Areas 1 and 5 support the core: area 1 protects the data while the system runs and area 5 when it changes version, and they meet when updating during a server switch ([scenario 7](#5-scenarios)). Area 6 cuts across all of them, because each one has its own security question.

## 1. Logical view

*What does the system do, and with which concepts?*

The system keeps the inventory of **one** collection center: what comes in, what is there, what goes out and who did each thing.

![Flow of a supply in the collection center: it comes in from the donor, is checked, stored, reserved for a request, packed and sent out to a destination; what cannot be used becomes unsuitable goods and is passed on to another organization (labels in Spanish)](../diagramas/flujo-de-insumos.png)

- **The flow of a supply is a state machine.** A supply comes in, is sorted, stored, reserved for a request, packed and sent out. Each step is an action that moves it from one state to another. It is described in the [supply flow](supply-flow.md).
- **The inventory is made of movements.** Each action in the flow is recorded as a movement, with its quantity, its unit, who did it and when. Stock levels are calculated by adding up the movements, instead of being stored as a number that gets overwritten. *To be decided in the inventory model ADR.*
- **Requests are information, not supplies.** An order does not move anything by itself: it triggers actions inside the center, and it has its own state machine.

| Concept | What it is | Status |
|---|---|---|
| Center | The installation of the system. There is one per installation. | [Designed](data-model/center-and-users.md) |
| User | A volunteer or coordinator of the center. | [Designed](data-model/center-and-users.md) |
| Supply and category | What each thing is and how it is classified: food, water, hygiene, medicine… | Pending: supply classification |
| Location, box | Where it is and what it is packed in. | Pending |
| Movement | Each action in the flow, with its quantity. | Pending |
| Request | An order for supplies and its response. | Pending |
| Change log | The numbered list of everything that changed, copied to the replica. | Proposed in [ADR-0002](../adr/0002-continuidad-del-servidor-local.md) |

**Supply classification** decides which categories, names and units all centers use. It is what will make it possible to compare and add up the inventory of many centers, in a central system or in any other that receives their data, and it is hard to change once there is data. It will be decided in its own ADR, based on the interviews. The categories will also change over time, so the list will need its own version (see the [development view](#3-development-view)).

## 2. Process view

*What happens at the same time, and what happens when something fails?*

This is the most delicate view of the system, because failures are part of the normal life of a center: power cuts, devices with no battery, Wi-Fi that does not reach every corner.

![Replica with manual switch: normal operation, computer failure, and the computer coming back as a replica (labels in Spanish)](../diagramas/replica.png)

**What happens at the same time:**

- **Several volunteers record at once**, each from their phone's browser, on the same server. Since they all write to the same place, there are no conflicts between devices ([ADR-0001](../adr/0001-modelo-de-despliegue.md)).
- **The server copies each change to the replica**, in order, over the local network ([ADR-0002](../adr/0002-continuidad-del-servidor-local.md)).
- **A phone out of range keeps its records** as «Pendiente de enviar» (*waiting to be sent*) and sends them when the signal comes back ([ADR-0004](../adr/0004-red-local-del-centro.md)).

**Mechanisms:**

| Mechanism | What it is for | Where |
|---|---|---|
| **Numbered change log** | Copying everything that changes to the replica, in order. Later, it will also be used to send the data to a central system. | ADR-0002 |
| **Terms** | Letting an old server know it is no longer the server. Every server switch or restore increases the term, and no two devices ever have the same one. | ADR-0002 |
| **Confirmation from the replica** | Not confirming a record until the replica has it, unless the replica does not answer within about 2 seconds («Sin réplica», *no replica*). | ADR-0002, ADR-0004 |
| **Manual server switch** | A person decides the switch, because only a person can check whether the computer is really off or only the Wi-Fi failed. | ADR-0002 |
| **Planned switchover** | If the failure can be seen coming, such as a battery running out, the server warns everyone, the phones send their pending records and the replica finishes copying before the switch, so nothing is left to review. | ADR-0002, ADR-0004 |
| **Records pending review** | What an old server recorded without copying it is not discarded: the coordinator reviews it. | ADR-0002 |
| **Unique identifier per record** | If a record arrives twice, the server does not duplicate it. | ADR-0004 |
| **Two timestamps per record** | The phone's and the server's, because the phone's clock may be wrong. | ADR-0004 |
| **Late records are accepted** | They reflect something that already happened. If they leave negative stock, they are flagged for review. | ADR-0004 |

**Guarantees.** The replica protocol must meet, under any combination of failures, the guarantees in [ADR-0002](../adr/0002-continuidad-del-servidor-local.md#garantías-del-protocolo): no two devices ever have the same term, a confirmed record can only be lost in the two cases the ADR lists, and an old server always ends up as a replica with the same data.

**How it is checked.** With tests that simulate failures (shutdowns, network cuts, restores and returns in any order). In addition, the protocol is planned to be specified in **TLA+**, a language for describing concurrent systems with mathematical precision, and its guarantees checked with its model checker (TLC), which goes through every combination of failures in a small model. Tests show that one case works; the model shows that no combination breaks a guarantee.

**The central system is a separate project.** Inside the center there is only one server at a time; across centers, there will be many centers that connect from time to time, send their change log and never receive orders from the central system. GLI is responsible for the format in which it exports or sends its data, which will be designed in its own ADR. In the ADRs, «segunda etapa» (*second stage*) refers to that connection.

## 3. Development view

*How is the software organized, versioned and released?*

- **A single application with several roles.** The same application works as the server, as the replica or, from the browser, as the client. The server serves the web interface to the phones, so **volunteers never install or update anything** ([ADR-0001](../adr/0001-modelo-de-despliegue.md)).
- **The specific technology is pending** (for example, Tauri or Electron). It will be decided in the technology ADR, which must respect what the earlier ADRs require: a built-in local server, running on modest devices, and signed updates.
- **Where the code will live** will be decided when programming starts: in this repository or in a separate one.

**Versions.** The application carries three numbers ([ADR-0005](../adr/0005-distribucion-y-actualizacion.md)):

| Number | What it protects | Rule |
|---|---|---|
| **Application version** (`MAJOR.MINOR.PATCH`) | That the center knows what it has installed and whether it is compatible | Semantic versioning. The major version changes when compatibility breaks. |
| **Data format version** | That a new version can read the data of an older one | Every change to the database is a numbered migration. Data is converted forward, never backward. |
| **Replica protocol version** | That the server and the replica understand each other | They compare it when they connect. The replica is updated first, then the server. |

When the supply classification exists, **the list of categories will also need its own version**, so that the central system can combine data from centers that use different lists.

**Releases.** Each version comes from a Git tag. GitHub Actions builds, signs and publishes the installers on GitHub Releases, and the ITVN website shows the download page. A center without internet can update from a file, and the application checks the signature all the same.

**Documentation.** Diagrams are text (LaTeX with TikZ) and are kept in the repository next to the documents ([how the project is documented](../guias/documentacion.md), in Spanish). They are changed in the same pull request as the document or ADR that changes them.

## 4. Physical view

*On which devices does each part run, and how are they connected?*

![Deployment model: the collection center's computer works as a local server and volunteers connect to it over the local network, without internet (labels in Spanish)](../diagramas/despliegue.png)

| Device | Role | What it has installed | What it stores |
|---|---|---|---|
| **The center's computer** | Server | The application | The whole inventory, in a single file |
| **The coordinator's tablet, Android phone or second computer** | Replica (optional) | The application | An up-to-date, encrypted copy of the inventory |
| **The volunteers' phones** | Clients | Nothing: they use the browser | Only the records waiting to be sent |

**The network** ([ADR-0004](../adr/0004-red-local-del-centro.md)):

- **The computer creates the Wi-Fi**, on the 2.4 GHz band, which reaches farther. If there are more volunteers than it can handle, a phone creates the network and the computer connects to it.
- **Volunteers connect with two QR codes**: one to join the Wi-Fi and another with the system's address.
- **If the computer fails**, the replica creates a network with the same name and password, and the phones reconnect on their own.
- **Connection security:** browsers use HTTP inside a password-protected Wi-Fi. The connection between the server and the replica is encrypted, because the replica stores the full inventory and the users' credentials.

**Without internet.** None of the above needs internet. When there is a connection, the application will look for updates and, if the center decides to, send its data to a central system.

## 5. Scenarios

*What happens in concrete situations?*

Each scenario goes through several views. They are used to check that the decisions fit together, and to find gaps that do not show up when reading each ADR on its own.

| # | Scenario | Views | How it is handled | Status |
|---|---|---|---|---|
| 1 | **A donation arrives and is recorded** | Logical, physical | A volunteer records it from their phone (`A1`); it is checked and stored (`A2`) or becomes unsuitable goods (`A3`). | Flow to be confirmed in interviews |
| 2 | **A volunteer records where the Wi-Fi does not reach** | Process, physical | The record stays «Pendiente de enviar» on the phone and is sent when the signal comes back, without being duplicated. | [ADR-0004](../adr/0004-red-local-del-centro.md) |
| 3 | **The computer shuts down in the middle of work** | Process, physical | The coordinator turns the replica into the server; the replica creates the network and the phones reconnect. | [ADR-0002](../adr/0002-continuidad-del-servidor-local.md) |
| 4 | **The coordinator turns the replica into the server, but the computer was still on** (only the Wi-Fi failed) | Process | When it reconnects, the computer sees a higher term, stops accepting records, and what it recorded becomes «pending review». | ADR-0002 |
| 5 | **The computer breaks and there was no replica** | Physical, process | The file is recovered from the disk, a backup is restored, or an initial count is done. On restore, the term goes up. | ADR-0002 |
| 6 | **A new version comes out and the center has no internet** | Development, physical | It is updated from a file; the application checks the signature and makes a backup before migrating the data. | [ADR-0005](../adr/0005-distribucion-y-actualizacion.md) |
| 7 | **The replica is updated and the computer fails before being updated** | Development, process | The replica, with the new version, becomes the server. The computer comes back with the old version, which does not understand the new protocol: it can neither be a replica nor hand over its pending records. | **Pending** (open question in ADR-0005) |
| 8 | **A volunteer leaves the center** | Logical | A coordinator deactivates their account; their past actions remain under their name. | [ADR-0003](../adr/0003-usuarios-y-acceso.md) |
| 9 | **A request arrives and there is only enough for part of it** | Logical | What is available is reserved (`A5`), sent (`S3`), and the rest stays pending. | Flow to be confirmed in interviews |
| 10 | **The center closes** | Logical, physical | What happens to what is left over and to the data. | **Pending** |

## What is missing

| Topic | Area | View | How it will be resolved |
|---|---|---|---|
| Supply classification | 3 | Logical | Its own ADR, based on the interviews |
| Inventory model: products, locations, boxes and movements | 3, 4 | Logical | ADR and [data model](data-model/README.md), once the flow is confirmed |
| Application technology | 5 | Development | Technology ADR, with a prototype |
| Updating during a server switch (scenario 7) | 1, 5 | Development, process | Extend ADR-0005 |
| TLA+ specification of the replica protocol | 1 | Process | Model with its results, linked from ADR-0002 |
| User experience: screens, timings and tests with volunteers | 2 | Scenarios | Its own documentation, based on the interviews |
| Format for exporting and sending the center's data | 7 | Logical | Its own ADR, before connecting to a central system |
| Transport tracking | All | All | In the medium term, if the initial phase goes well |

## References

- Philippe Kruchten, "[The 4+1 View Model of Architecture](https://www.cs.ubc.ca/~gregor/teaching/papers/4+1view-architecture.pdf)", *IEEE Software* 12(6), 1995. The view model this document follows.
- ISO/IEC/IEEE 42010, *Architecture description*. The standard that defines how an architecture is described with views.
- [Leslie Lamport, *The TLA+ Home Page*](https://lamport.azurewebsites.net/tla/tla.html). The language planned for specifying the replica protocol.
