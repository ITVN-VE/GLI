# Data model

*Translation of [modelo-de-datos/README.md](../../modelo-de-datos/README.md), last synced on 2026-12-15. The Spanish version is the reference: if they differ, the Spanish one is correct.*

This folder describes what information each part of the system stores and how it is organized. There is one document for each part of the model, and all of them follow the principles and conventions on this page.

Decisions that had reasonable alternatives are explained in the [ADRs](../../adr/README.md) (in Spanish). This folder describes the result.

## The schema

The file [`esquema.dbml`](../../modelo-de-datos/esquema.dbml) defines all the tables, their fields, the lists of values and the relationships. It is written in [DBML](https://dbml.dbdiagram.io/docs/) (*Database Markup Language*), a text language for describing databases. Table and field names are in English; the notes inside the file are in Spanish.

- **It is the source of the model.** The documents in this folder explain the schema in plain language, but the exact definition is in the schema. If a table changes, the schema and the document that explains it are updated in the same pull request.
- **To see it as a diagram**, copy the contents of the file and paste them into [dbdiagram.io](https://dbdiagram.io). There you can move the tables around and see how they relate.
- Since it is text, every pull request shows exactly which table or field changed.

## Documents

| Document | What it describes | System |
|---|---|---|
| [Center and users](center-and-users.md) | The collection center, the people who use the system and the list of Venezuelan states. | Inventory |

## Principles

- **The center is autonomous.** Each installation creates its own center and owns its data. No internet or permission from anyone is needed to start working ([ADR-0001](../../adr/0001-modelo-de-despliegue.md)).
- **One installation, one center.** If a center has several warehouses or rooms, they are locations within the same center, not separate centers.
- **The center links to the central system; the central system does not create it.** When the central system exists (second stage), each center will request to join it ([proposal](../proposal.md), section 5.4), and the design must not prevent a center from also linking to other systems, such as that of the organization it works with. That link will be designed in due time, in a table of its own, without changing the existing tables.
- **Unique identifiers without coordination.** Every table uses a **UUID version 7** ([RFC 9562](https://www.rfc-editor.org/rfc/rfc9562)) as its identifier: a random number that each device generates on its own, without internet, and that in practice never repeats. It starts with the creation date, which keeps records in order. This way, when the data of many centers is combined in the central system, no two records will have the same identifier.
- **Nothing is deleted.** Records are not removed: their `status` changes instead (for example, a center is *closed* and a user is *deactivated*). This keeps the full history, and every action stays attributed to whoever did it.
- **Only what is needed is stored.** Every piece of personal data that is not stored is one that cannot leak. Before adding a field with information about people, it must be possible to explain what it is for.
- **Codes, not names.** When a value comes from a list (the state, the role, the status), its code is stored, not the text shown on screen. This way, statistics do not depend on how each name was written.
- **Dates in UTC.** Dates and times are stored in Coordinated Universal Time (UTC), and the screen shows them in Venezuelan time (UTC−4).

## Conventions

- **Names of tables, fields and list values are in English**, like the code. The Spanish documentation and the schema notes are in Spanish. The [glossary](#glossary) maps each term to its name in the model.
- Everything in lowercase with underscores (*snake_case*): `primary_contact_id`, `created_at`.
- **Tables in plural:** `centers`, `users`. This avoids SQL reserved words, such as `user`.
- Fields that point to another table end in `_id`: `primary_contact_id`.
- Dates and times end in `_at` (`created_at`, `last_login_at`), except those that mark a limit, such as `locked_until`.
- Types are described in general terms (text, number, date and time). The specific type depends on the database that is chosen.

## Glossary

| Spanish term | English | In the model |
|---|---|---|
| Centro de acopio | Collection center | `centers` (table), `collection_center` (center type) |
| Responsable del centro | Person in charge of the center | `primary_contact_id` |
| Entidad federal (estado) | Federal entity (state) | `state`, with the list `ve_state` |
| Municipio, parroquia | Municipality, parish | `municipality`, `parish` |
| Punto de referencia | Landmark | `landmark` |
| Situación (activo, en pausa, cerrado…) | Status (active, paused, closed…) | `status` |
| Usuario | User | `users` |
| Voluntario, coordinador | Volunteer, coordinator | `volunteer`, `coordinator` (list `user_role`) |
| PIN o contraseña | PIN or password | `credential_hash` (only its Argon2id hash) |
| Desactivado | Deactivated | `deactivated` |

## Still to be designed

- **Locations, products, boxes and movements:** the inventory itself. Each action in the [supply flow](../supply-flow.md) will be a type of movement. They will be designed based on the interviews, using Boxtribute's model as a reference, along with its known limitations (for example, the lack of an expiry date and of donation records).
- **Change log:** the table with the numbered changes and their terms proposed in [ADR-0002](../../adr/0002-continuidad-del-servidor-local.md).
- **Central system:** its own model, including the links with the centers. Second stage.

## Open questions

- Should the tables carry the center's identifier (`center_id`) to make it easier to send data to the central system, even though each installation has only one center?
