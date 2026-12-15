# Center and users

*Translation of [centro-y-usuarios.md](../../modelo-de-datos/centro-y-usuarios.md), last synced on 2026-12-15. The Spanish version is the reference: if they differ, the Spanish one is correct.*

Part of the inventory system's [data model](README.md): the collection center that each installation uses and the people who work with the system. It follows the common [principles and conventions](README.md#principles).

## Schema

These tables are defined in the data model's [schema](../../modelo-de-datos/esquema.dbml), in the `centers` and `users` tables. This document explains each field; the schema is the exact definition. To see them as a diagram, see [how to view the schema](README.md#the-schema).

## Center (`centers`)

The collection center this installation uses. There is one per installation.

| Field | Type | Required | Description |
|---|---|---|---|
| `id` | UUID v7 | Yes | Unique identifier of the center. Generated at installation. |
| `name` | Text | Yes | For example, "Centro de acopio Parroquia San Juan". Not unique: two centers can have the same name. |
| `type` | List | Yes | `collection_center`, `shelter`, `distribution_point` or `other`. Provisional list, to be confirmed in the interviews. |
| `organization` | Text | No | Who runs the center: a parish, an NGO, a community council… In the second stage it may become a table of its own. |
| `primary_contact_id` | User | Yes | The person in charge and main contact of the center. Must be a user with the coordinator role. At installation it is whoever creates the center, but it can change later. |
| `country` | ISO 3166-1 code | Yes | Always `VE` for now. Not shown on screen. |
| `state` | ISO 3166-2 code | Yes | The federal entity. Chosen from the [list of federal entities](#federal-entities). |
| `municipality` | Text | Yes | Free text for now. See *Open questions*. |
| `parish` | Text | No | Free text for now. |
| `address` | Text | No | Address of the center. |
| `landmark` | Text | No | A reference point. For example, "frente a la panadería La Esquina" (*opposite La Esquina bakery*). |
| `phone` | Text | No | Contact phone number of the center, in international format: `+582121234567`. |
| `status` | List | Yes | `active`, `paused` or `closed`. A center is never deleted: it is closed. |
| `created_at` | Date and time (UTC) | Yes | When the center was registered in the system. Filled in automatically. |
| `updated_at` | Date and time (UTC) | Yes | Last change to the center's data. Filled in automatically. |

## User (`users`)

Each person who uses the center's system: volunteers and coordinators. How they log in, how they recover access and what each role can do is explained in [ADR-0003: Users and access](../../adr/0003-usuarios-y-acceso.md) (in Spanish).

| Field | Type | Required | Description |
|---|---|---|---|
| `id` | UUID v7 | Yes | Unique identifier of the user. |
| `full_name` | Text | Yes | First and last name. |
| `phone` | Text | Yes | Used to log in to the system. Required and unique, in international format: `+584141234567`. |
| `email` | Text | No | Contact detail. If given, it is unique. |
| `role` | List | Yes | `volunteer` or `coordinator`. |
| `credential_hash` | Text | Yes | The PIN (volunteers) or password (coordinators), stored with Argon2id. Never stored as is. |
| `must_change_credential` | Yes or no | Yes | If yes, the user must choose a new PIN or password at login. Used when a coordinator assigns a temporary one. |
| `status` | List | Yes | `active` or `deactivated`. A user is never deleted: they are deactivated, and their open sessions are closed. |
| `failed_login_attempts` | Number | Yes | Consecutive failed login attempts. Goes back to zero after a successful login. |
| `locked_until` | Date and time (UTC) | No | If set, the user cannot log in until that time. |
| `last_login_at` | Date and time (UTC) | No | The last time the user logged in. |
| `created_at` | Date and time (UTC) | Yes | Filled in automatically. |
| `updated_at` | Date and time (UTC) | Yes | Filled in automatically. |

Date of birth, national ID number and other personal data the system does not need are not stored.

## Federal entities

A fixed list included in the application, with the codes from the [ISO 3166-2:VE](https://www.iso.org/obp/ui/#iso:code:3166:VE) standard: 23 states, the Capital District and the Federal Dependencies. The `state` field stores the code, using the `ve_state` list in the schema.

| Code | Name |
|---|---|
| `VE-A` | Distrito Capital |
| `VE-B` | Anzoátegui |
| `VE-C` | Apure |
| `VE-D` | Aragua |
| `VE-E` | Barinas |
| `VE-F` | Bolívar |
| `VE-G` | Carabobo |
| `VE-H` | Cojedes |
| `VE-I` | Falcón |
| `VE-J` | Guárico |
| `VE-K` | Lara |
| `VE-L` | Mérida |
| `VE-M` | Miranda |
| `VE-N` | Monagas |
| `VE-O` | Nueva Esparta |
| `VE-P` | Portuguesa |
| `VE-R` | Sucre |
| `VE-S` | Táchira |
| `VE-T` | Trujillo |
| `VE-U` | Yaracuy |
| `VE-V` | Zulia |
| `VE-W` | Dependencias Federales |
| `VE-X` | La Guaira |
| `VE-Y` | Delta Amacuro |
| `VE-Z` | Amazonas |

The standard does not use the code `VE-Q`. `VE-X` corresponds to the former Vargas state, which the standard renamed La Guaira in 2020.

## Open questions

- What **types of center** exist in practice? The current list is provisional.
- Should the **official codes for municipalities and parishes** be used from the start instead of free text? They would make statistics by area more reliable, but they require including and maintaining a list of more than 300 municipalities.
