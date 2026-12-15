# GLI · Gestión Logística de Insumos

**GLI** (Gestión Logística de Insumos) es un sistema de código abierto para que los centros de acopio registren, controlen y despachen los insumos que reciben y distribuyen durante emergencias en Venezuela. Funciona sin internet, en la red local de cada centro.

Es un proyecto de la **ITVN** (Iniciativa Tecnológica Venezolana para la Nación).

> **Estado actual:** Fase I, planteamiento del problema y propuesta. Todavía no hay código: el proyecto está entrando en su fase de investigación.

*[English summary below](#english-summary)*

## El problema

Tras los terremotos del 24 de junio de 2026, que golpearon con especial fuerza al estado La Guaira, miles de ciudadanos, instituciones y organizaciones abrieron centros de acopio en todo el país. Pero cada uno llevó sus propias cuentas, y no existió una vista común de qué había en cada centro, qué necesitaba cada zona ni qué había llegado realmente a su destino.

No existe una herramienta común que permita a los centros de acopio llevar sus cuentas en orden y con los mismos datos. Es lo primero que hace falta para que puedan coordinarse entre sí y rendir cuentas ante quienes donan.

## La propuesta

GLI es el sistema de inventario de un centro de acopio, para sus voluntarios y coordinadores. Se desarrollará por etapas:

1. **Inventario del centro** (fase inicial): recepción, clasificación, almacén, preparación y despacho de los insumos, con un seguimiento básico de los envíos: qué salió, hacia dónde y si llegó.
2. **Seguimiento del transporte** (a mediano plazo, si la fase inicial funciona bien): conductor, vehículo, puntos de control del recorrido y costo aproximado.

**Lo que GLI no incluye.** Reunir la información de muchos centros en un sistema central es otro proyecto de la ITVN. GLI funciona por completo sin él y podrá exportar sus datos en un formato abierto y documentado, que cualquier otro sistema pueda leer.

El [planteamiento de la Fase I](docs/planteamiento.md) describía tres componentes, incluido el sistema central. Desde entonces, ese componente se separó como proyecto propio.

## Documentos

| Pregunta | Documento |
|---|---|
| ¿Qué problema resuelve el proyecto? | [Planteamiento del problema y propuesta](docs/planteamiento.md) · [English](docs/en/proposal.md) |
| ¿Cómo funciona un centro de acopio? | [Flujo de insumos](docs/logica/flujo-de-insumos.md) |
| ¿Cómo está hecho el sistema? | [Arquitectura](docs/arquitectura.md) |
| ¿Por qué está hecho así? | [Decisiones de arquitectura (ADR)](docs/adr/README.md) |
| ¿Qué información guarda? | [Modelo de datos](docs/modelo-de-datos/README.md) |
| ¿Cómo se participa y cómo se documenta? | [Guía para participar](CONTRIBUTING.md) · [Guías](docs/guias/documentacion.md) |

## Base tecnológica

El sistema de inventario debe funcionar sin internet: cada centro de acopio lo instala en una computadora, que funciona como servidor local, y los voluntarios se conectan a ella desde el navegador de sus teléfonos por la red local. Esta propuesta se explica en el [ADR-0001: Modelo de despliegue](docs/adr/0001-modelo-de-despliegue.md).

GLI no parte de cero. Estos sistemas usados en ayuda humanitaria se toman como referencia:

- **[Boxtribute](https://github.com/boxwise/boxtribute)**, de Stichting Boxwise (Apache-2.0). Inventario de donaciones en especie, nacido de voluntarios en el terreno. Referencia para el modelo de datos.
- **[Sahana Eden](https://github.com/sahana/eden)**, de la Sahana Software Foundation (MIT). Gestión de emergencias. Referencia para los catálogos de insumos y las presentaciones de cada artículo.
- **[Human Essentials](https://github.com/rubyforgood/human-essentials)**, de Ruby for Good (MIT). Inventario de bancos de artículos básicos. Referencia para un artículo base común a todos y para calcular las existencias a partir de los movimientos.
- **[SUMA/LSS](https://www.paho.org/es/temas/respuesta-emergencias-salud-desastres/sistema-lss)**, de la Organización Panamericana de la Salud. Manejo de suministros humanitarios en América Latina y el Caribe. Sus 10 categorías y sus 3 prioridades son la base de la clasificación de insumos. No es de código abierto, y GLI no reproduce su lista de artículos.

La tecnología concreta se decidirá en un próximo ADR.

## Cómo participar

El proyecto busca centros de acopio que quieran contar su experiencia, desarrolladores y organizaciones que trabajen en emergencias. Lee la [guía para participar](CONTRIBUTING.md) o abre un *issue* en este repositorio.

## Licencia

[Apache-2.0](LICENSE)

---

## English summary

**GLI** (*Gestión Logística de Insumos*, Supply Logistics Management) is an open-source system for collection centers (*centros de acopio*) to record, control and dispatch the supplies they receive and distribute during emergencies in Venezuela. It works without internet, on each center's local network. It is a project of **ITVN** (*Iniciativa Tecnológica Venezolana para la Nación*, Venezuelan Technology Initiative for the Nation).

After the earthquakes of 24 June 2026, which hit the state of La Guaira especially hard, thousands of citizens, institutions and organizations opened collection centers across the country. Each one kept its own records, and there was no shared view of what each center had, what each area needed, or what actually reached its destination.

GLI is the inventory system of a single collection center, developed in stages:

1. **Center inventory** (initial phase): receiving, sorting, storage, packing and dispatch of supplies, with basic shipment tracking.
2. **Transport tracking** (medium term, if the initial phase goes well): driver, vehicle, route checkpoints and approximate cost.

Consolidating the information of many centers in a central system is a separate ITVN project. GLI works fully without it and will export its data in an open, documented format.

The project is currently in Phase I (problem statement and proposal) and is starting its research phase. The inventory system must work without internet: each collection center installs it on a computer that acts as a local server, and volunteers connect to it from their phones' browsers over the local network. Existing humanitarian systems serve as a reference: [Boxtribute](https://github.com/boxwise/boxtribute) for the data model, [Sahana Eden](https://github.com/sahana/eden) and [Human Essentials](https://github.com/rubyforgood/human-essentials) for supply catalogs and inventory movements, and PAHO's [SUMA/LSS](https://www.paho.org/en/topics/health-emergencies-and-disaster-response/lss-system) for the top-level supply categories and priorities.

Read the full document: [Problem statement and proposal](docs/en/proposal.md). The [English documentation](docs/en/README.md) also covers the architecture, the supply flow and the data model.
