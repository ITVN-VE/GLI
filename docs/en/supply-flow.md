# Flow of supplies in a collection center

*Translation of [flujo-de-insumos.md](../logica/flujo-de-insumos.md), last synced on 2026-12-15. The Spanish version is the reference: if they differ, the Spanish one is correct.*

This document describes how a supply moves inside a collection center, from the moment it arrives until it leaves. It describes it as a **state machine**: the *states* a supply can be in and the *actions* that move it from one to another.

It is the basis of the inventory system. Each action in the flow will be a **movement** recorded in the inventory, and the [data model](data-model/README.md) will be designed from it. In the [architecture](architecture.md), it is part of the logical view.

> **The flow is a hypothesis.** It is built from the first interviews with volunteers from collection centers and from the study of other humanitarian logistics systems, such as Sahana Eden and Boxtribute. Each interview confirms, corrects or extends it. If an interview contradicts the diagram, the diagram changes.

![Flow of a supply in the collection center: it comes in from the donor, is checked, stored, reserved for a request, packed and sent out to a destination; what cannot be used becomes unsuitable goods and is passed on to another organization (labels in Spanish)](../diagramas/flujo-de-insumos.png)

## How to read the diagram

Each element has a code:

| Prefix | Type | What it is |
|---|---|---|
| `E` | State (*estado*) | Where or how a supply is: received, in storage, dispatched… |
| `A` | Action (*acción*) | Something someone does that moves a supply from one state to another. Each action is an inventory movement. |
| `X` | External actor | Someone outside the center: donor, requester, destination… |
| `S` | Request (*solicitud*) | The states of an order for supplies, which has its [own state machine](#requests). |

The center has three zones: **intake** (green), **center** or inventory (blue) and **outgoing** (orange). Whatever leaves the main path is in red.

**A single batch can be spread across several states.** Of 100 kg of rice, 60 may be in storage, 30 reserved and 10 dispatched. That is why the inventory does not store "the state of the batch", but the quantities that went through each action. The stock in each state is calculated by adding up those movements.

## States

| Code | State | Zone | What it means | Validation |
|---|---|---|---|---|
| `E1` | Received | Intake | It arrived, but nobody has checked it yet. | Hypothesis |
| `E7` | Unsuitable (*merma*) | Intake | It was received but does not serve the center's purpose. It is waiting to be handed to another organization. | Seen |
| `E8` | Passed on | Intake | The unsuitable goods have gone to another organization. Final state. | Seen |
| `E2` | In storage | Center | Suitable, stored and available. | Hypothesis |
| `E3` | Reserved | Center | Set aside to answer a request, but still in the center. | Hypothesis |
| `E4` | Packed | Center | Packed in boxes, bags or kits and ready to go out. | Seen |
| `E9` | Written off | Center | Lost, damaged, expired or stolen. It no longer counts as stock. Final state. | Hypothesis |
| `E5` | Dispatched | Outgoing | It left the center and is on its way. | Hypothesis |
| `E6` | Delivered | Outgoing | It reached its destination. For the center, it is gone. Final state. | Hypothesis |
| `E10` | Handed to people | Outgoing | People received it directly at the center. Final state. | To be validated |

## Actions

| Code | Action | From state to state | What it is | Validation |
|---|---|---|---|---|
| `A1` | Receive | `X1` → `E1` | The supply arrives and someone records it. | Hypothesis |
| `A2` | Sort: suitable | `E1` → `E2` | It is checked, judged useful and stored. | Seen |
| `A3` | Sort: unsuitable | `E1` → `E7` | It is judged not to serve the center's purpose. | Seen |
| `A4` | Pass on | `E7` → `E8` | The unsuitable goods are handed to another organization. | Seen |
| `A5` | Reserve | `E2` → `E3` | A quantity is set aside for a request. | Seen |
| `A6` | Release | `E3` → `E2` | What was reserved becomes available again. | Hypothesis |
| `A7` | Pack | `E2` or `E3` → `E4` | The boxes or kits that will go out are put together. | Seen |
| `A8` | Dispatch | `E4` → `E5` | The load leaves the center for a destination. | Hypothesis |
| `A9` | Confirm delivery | `E5` → `E6` | Someone at the destination confirms it arrived. | Hypothesis |
| `A10` | Write off | `E2` → `E9` | It is recorded that something in storage was lost, damaged, expired or went missing. | Hypothesis |
| `A11` | Return | `E5` → `E2` | Something that went out comes back to the center. | To be validated |
| `A12` | Unpack | `E4` → `E2` | A box that was already packed is opened and its contents go back to storage. | To be validated |
| `A13` | Reclassify | `E2` → `E7` | Something already in storage becomes unsuitable goods. | To be validated |
| `A14` | Hand to people | `E4` or `E2` → `E10` | The center hands supplies directly to people, with no dispatch in between. | To be validated |

In the *Validation* column:

- **Seen:** at least one interviewee described it.
- **Hypothesis:** it is reasonable to assume, but nobody has confirmed it yet.
- **To be validated:** we suspect it happens, but nobody has mentioned it. In the diagram, these are the dashed arrows.

An element is considered **confirmed** when at least three different centers describe it, or two if one of them showed it with a document.

## External actors

| Code | Actor | What they do |
|---|---|---|
| `X1` | Donor | Brings supplies to the center: individuals, companies, churches, other centers. |
| `X2` | Requester | Asks for supplies: a shelter, an affected area, another center, someone who coordinates a directory. |
| `X3` | Destination | Receives what is dispatched: an affected area, a shelter or an organization. |
| `X4` | Receiving organization | Receives the unsuitable goods: churches and foundations that can make use of them. |
| `X5` | People | Receive directly at the center: those affected, neighbors, families. The system does not record their personal data ([proposal](proposal.md), section 6). |

## Requests

A request does not move supplies by itself. It is information that comes from outside and triggers actions inside the center: reserve (`A5`), pack (`A7`) and dispatch (`A8`). That is why it has its own state machine.

![States of a request: received, answered with a reservation, partially fulfilled and fulfilled; from any of the first three it can be cancelled or expire (labels in Spanish)](../diagramas/solicitudes.png)

| Code | State | What it means |
|---|---|---|
| `S1` | Received | The order arrived and someone saw it. |
| `S2` | Answered | The center answered with what it can send ("I have this") and reserved it. |
| `S3` | Partially fulfilled | Part of it was sent and the rest is missing. |
| `S4` | Fulfilled | Everything reserved was sent. Final state. |
| `S5` | Cancelled or expired | It was cancelled or time ran out before it was fulfilled. Final state. |

## What is not known yet

- **The order between reserving and packing.** Are boxes packed before knowing where they go (`E2` → `E4`) or after they are reserved (`E3` → `E4`)? That is why there are two `A7` arrows.
- **The steps to be validated:** whether returns (`A11`), boxes that are unpacked (`A12`) and stored supplies that become unsuitable when they expire (`A13`) exist.
- **Whether unsuitable goods go through storage** or leave straight from intake.
- **Whether the center hands supplies directly to people** (`A14`), and whether it does so with bags already packed (from `E4`) or by taking from the shelves (from `E2`).
- **Whether medicines follow their own flow**, with batch, expiry date and a responsible person.

## What affects the whole flow

Some conditions are not a step in the flow, but affect all of it:

| Code | Topic | Where it is covered |
|---|---|---|
| `T1` | People and roles: who does each action and who decides | [ADR-0003: Users and access](../adr/0003-usuarios-y-acceso.md) (in Spanish) |
| `T2` | Recording and information: how each movement is recorded | [Architecture](architecture.md), process view |
| `T3` | Infrastructure: electricity, network and devices | [ADR-0001](../adr/0001-modelo-de-despliegue.md) and [ADR-0004](../adr/0004-red-local-del-centro.md) (in Spanish) |
| `T4` | Life cycle of the center: how it opens, how long it lasts and how it closes | Pending |
| `T5` | Special supplies: medicines, perishable food, clothing | Pending: supply classification |

## Relation to the data model

- **Each action will be a type of inventory movement**, with its quantity, its unit, who did it and when.
- **Stock levels are calculated** by adding up the movements, instead of being stored as a number that gets overwritten. This fits with the change log in [ADR-0002](../adr/0002-continuidad-del-servidor-local.md) and with the records that arrive late in [ADR-0004](../adr/0004-red-local-del-centro.md). The decision will be made in the inventory model ADR.
- **The tables for products, locations, boxes and movements** will be designed when the interviews confirm the flow ([still to be designed](data-model/README.md#still-to-be-designed)).
