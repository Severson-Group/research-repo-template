# AMDC Cabinet Specification Instructions <!-- omit from toc -->

**Guidelines and a starter template for documenting the hardware interface between a power electronics cabinet and the AMDC.**

## Table of Contents <!-- omit from toc -->

- [Purpose of Document](#purpose-of-document)
- [Documentation Best Practices](#documentation-best-practices)
- [AMDC Cabinet Specification Template](#amdc-cabinet-specification-template)
- [Example AMDC Cabinet Specifications](#example-amdc-cabinet-specifications)
- [Related Issues / PRs](#related-issues--prs)

## Purpose of Document

This article provides instructions and a Markdown template for creating an `amdc-cabinet-specification.md` file. Every power electronics cabinet folder in a research repository should include this document alongside its `README.md` to record component details, electrical and grounding diagrams, AMDC port mappings, and firmware sensor indices.

## Documentation Best Practices

When creating an `amdc-cabinet-specification.md` for your cabinet, follow these conventions:

- **Connection Diagram:** Include a high-level connection diagram at the top of the document. We encourage using an embedded [Mermaid](https://mermaid.js.org/) flowchart (as in the `bp6-cabinet` example) with distinct line styles for DB15/DB9 cables (`---`), miscellaneous wiring (`...`), and power cables (`===`), labeled with the physical cable labels used in the cabinet. If you prefer an exported schematic image, use a lightweight `.svg` file (under 40 kB when possible) stored in `./images/` or `./cad/cabinet-schematic/`.
- **Main Components Table:** List all major hardware components along with their serial numbers (link to their board logs), revision / part numbers, homepage links, schematic links, and any critical hardware-specific notes (e.g., "reversed power polarity").
- **AMDC Connections (Including Expansion Port):** Always document both the power stack interface and the sensing interface (i.e., AMDS). Even if a cabinet only uses a subset of expansion ports, always include the `Expansion Port` table (specified below) so firmware developers have a single source of truth.
- **Sensor Mappings:** Document every current and voltage sensor, including sensor model, serial number (linked to the sensor card board log), AMDS port index, firmware channel index, physical cable/terminal label, turns through the window, and peak measurement rating.
- **Cabinet Grounding Connections:** Include a dedicated grounding diagram (as in the `bp6-cabinet` example) saved as a `.svg` file in `./images/` to clearly show chassis, power supply, signal, and earth ground connections.
- **Firmware References:** Keep the footnote links to the relevant AMDC firmware functions (`pwm_set_duty`, `gp3io_mux_set_device`, `timing_manager_enable_sensor`, `amds_get_data`, etc.) and AMDC documentation pages for easy reference to immediately map hardware labels to code.

## AMDC Cabinet Specification Template

Copy the template below into your cabinet's `amdc-cabinet-specification.md` and replace the italicized placeholders with your cabinet's details:

````markdown
# _Cabinet Name_ AMDC Connections <!-- omit from toc -->

**This article outlines the interface between _cabinet name_ hardware and the AMDC.**

## Table of Contents <!-- omit from toc -->

- [Purpose of Document](#purpose-of-document)
- [Connection Diagram of the Main Components](#connection-diagram-of-the-main-components)
- [Details of the Main Components](#details-of-the-main-components)
- [AMDC (SNXX) Connections](#amdc-snxx-connections)
  - [Power Stack Interface](#power-stack-interface)
  - [Expansion Port](#expansion-port)
- [Sensor Mappings](#sensor-mappings)
  - [Current Sensor Mappings](#current-sensor-mappings)
  - [Voltage Sensor Mappings](#voltage-sensor-mappings)
- [Cabinet Grounding Connections](#cabinet-grounding-connections)
- [Related Issues / PRs](#related-issues--prs)

## Purpose of Document

This document provides detailed information about the components and their connections in the _cabinet name_.

## Connection Diagram of the Main Components

> [!Note]
> Update the Mermaid diagram below to match your cabinet's hardware and physical cable labels. Delete this note before committing.

```mermaid
flowchart LR
  AMDC[AMDC]

  PS1[Power Stage 1]
  PS2[Power Stage 2]

  AMDS1[AMDS 1]

  subgraph Load
  M1@{ shape: h-cyl, label: Machine / Load}
  end

  subgraph Terminals
  Term1@{ shape: stadium, label: Terminal 1}
  Term2@{ shape: stadium, label: Terminal 2}
  end

  ES1[Eddy Current Sensor 1]

  AMDC -- PS1 --> PS1
  AMDC -- PS2 --> PS2

  PS1 == U1,V1,W1 ==> AMDS1
  PS2 == U2,V2,W2 ==> AMDS1

  AMDS1 == U1,V1,W1 ==> Term1
  AMDS1 == U2,V2,W2 ==> Term2

  Term1 == U1,V1,W1 ==> M1
  Term2 == U2,V2,W2 ==> M1

  M1 -.-> ES1 -- Eddy1 --> AMDC
  M1 -.-> Encoder -- Encoder --> AMDC

  AMDS1 -- AMDS1 --> AMDC
```

The diagram above shows the electrical connections between different components in the cabinet. The shape of the lines corresponds to the connection types as:

- Normal (`---`): DB15/DB9 cables
- Dotted (`...`): Miscellaneous wiring
- Thick (`===`): Power cables

The labels on each line correspond to the actual labels on the connections in the cabinet.

## Details of the Main Components

| Component name | AIN / SN | Rev. / Part # | Link to Homepage | Link to Schematic | Notes |
| :-: | :-: | :-: | :-: | :-: | :- |
| AMDC | _`SNXX`_ | _Rev. F_ | [AMDC website](https://docs.amdc.dev/index.html) | _[AMDC schematic](https://github.com/Severson-Group/AMDC-Hardware)_ | _Link to AMDC board log._ |
| AMDS mainboard | _`SNXX`_ | _Rev. D_ | [AMDS page](https://docs.amdc.dev/accessories/amds/mainboard/index.html) | _[AMDS schematic](https://github.com/Severson-Group/AMDS)_ | _Link to AMDS board log._ |
| Current sensor card | _`SNXX`_ | _Rev. C_ | [Current card page](https://docs.amdc.dev/accessories/amds/sensor-cards/current/index.html) | _[Current card schematic](https://github.com/Severson-Group/AMDS)_ | _Note sensor model (e.g., LA-100P) and board log link._ |
| _Power stage / Amplifier_ | _`SNXX`_ | _Rev. / PN_ | _[Homepage](#)_ | _[Schematic](#)_ | _Key details, notes, or board log link._ |
| _DC power supply_ | --- | _Part #_ | _[Vendor page](#)_ | --- | _Voltage rating and what it powers._ |

## AMDC ([_SNXX_](https://docs.google.com/spreadsheets/d/1Wz7-Q1zqMNctXVhFj-mTXHEhWs2TvYa9FaIUXPfBjDw/edit?usp=sharing)) Connections

### Power Stack Interface

> [!Note]
> For linear amplifier cabinets using a DAC board or relay enable/disable signals, adapt this table (or add sub-tables) to list the DAC channels and PWM enable channels. Delete this note before committing.

| AMDC Schematic Label | Label on DB-15 Cable | Connected to | Firmware PWM Index $^\dagger$ |
| :-: | :-: | :-: | :-: |
| `CON10A - top` | _`PS1`_ | _`Power Stage 1`_ | `U1`: 0 <br>`V1`: 1 <br>`W1`: 2 |
| `CON10A - bottom` | _`PS2`_ | _`Power Stage 2`_ | `U2`: 3 <br>`V2`: 4 <br>`W2`: 5 |

$\dagger$ - These indices are used in the [`pwm_set_duty(pwm_channel_e channel, double duty)`](https://github.com/Severson-Group/AMDC-Firmware/blob/6eea3d6e4e5d0a44852ddd3233975ac0039c65a8/sdk/app_cpu1/common/drv/pwm.c#L281) function as the channel number to set the duty-cycle of each phase leg. See [the AMDC's Power Stack Interface article](https://docs.amdc.dev/hardware/subsystems/power-stack.html).

### Expansion Port

| AMDC Schematic Label | Label on DB-15 Cable | Connected to $^\dagger$ | Timing Manager $^\ddagger$ | Device Base Address $^\S$ | Sensor Base Address $^\star$ |
| :-: | :-: | :-: | :-: | :-: | :-: |
| `CON9 - top` | _`AMDS1`_ | _`AMDS 1`_ | `AMDS_1` | `GP3IO_MUX_1_BASE_ADDR` | --- |
| `CON9 - bottom` | _`Eddy1`_ | _`Eddy Current Sensor 1`_ | `EDDY_2` | `GP3IO_MUX_2_BASE_ADDR` | `EDDY_CURRENT_SENSOR_2_BASE_ADDR` |
| `CON11 - top` | _`Unused`_ | --- | --- | `GP3IO_MUX_3_BASE_ADDR` | --- |
| `CON11 - bottom` | _`Unused`_ | --- | --- | `GP3IO_MUX_4_BASE_ADDR` | --- |

$\dagger$ - The target device determines the device number in the [`gp3io_mux_set_device(uint32_t base_addr, gp3io_mux_device_t device)`](https://github.com/Severson-Group/AMDC-Firmware/blob/30f5ec518a816bccbb46d29f7b01af156e53368b/sdk/app_cpu1/common/drv/gp3io_mux.c#L20) function. See [the GPIO Port Mux Driver article](https://docs.amdc.dev/firmware/arch/drivers/gpio-mux.html#amdc-rev-e-and-beyond).

$\ddagger$ - These indices are used in the [`timing_manager_enable_sensor(sensor_e sensor)`](https://github.com/Severson-Group/AMDC-Firmware/blob/30f5ec518a816bccbb46d29f7b01af156e53368b/sdk/app_cpu1/common/drv/timing_manager.c#L316) function as the sensor number. See [the Timing Manager article](https://docs.amdc.dev/firmware/arch/timing-manager.html#driver-interface).

$\S$ - These indices are used in the [`gp3io_mux_set_device(uint32_t base_addr, gp3io_mux_device_t device)`](https://github.com/Severson-Group/AMDC-Firmware/blob/30f5ec518a816bccbb46d29f7b01af156e53368b/sdk/app_cpu1/common/drv/gp3io_mux.c#L20) function as the base address.

$\star$ - These indices are used in the [`eddy_current_sensor_read_x_voltage(uint32_t base_addr)`](https://github.com/Severson-Group/AMDC-Firmware/blob/30f5ec518a816bccbb46d29f7b01af156e53368b/sdk/app_cpu1/common/drv/eddy_current_sensor.c#L104) and [`eddy_current_sensor_read_y_voltage(uint32_t base_addr)`](https://github.com/Severson-Group/AMDC-Firmware/blob/30f5ec518a816bccbb46d29f7b01af156e53368b/sdk/app_cpu1/common/drv/eddy_current_sensor.c#L111) functions as the base address. See [the Eddy Current Sensor Driver article](https://docs.amdc.dev/firmware/arch/drivers/eddy-current-sensor.html).

## Sensor Mappings

> [!Note]
> If your cabinet uses multiple AMDS boards, you may split the tables by AMDS unit (e.g., `### AMDS 1 (SNXX)`). Remove the Voltage Sensor Mappings subsection if your cabinet does not use voltage sensor cards. Add a Daisy Chain Connection section if applicable. Delete this note before committing.

### Current Sensor Mappings

| Current Sensor | SN | Firmware AMDS Port Index $^\dagger$ | Firmware Current Sensor Index $^\ddagger$ | Label on Power Cable / Terminal | Turns Through Window | Max Current (Apk) |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| _`LA-100-P`_ | _`SNXX`_ | `1` | `AMDS_CH_1` | _`U1`_ | _1_ | _160_ |
| _`LA-100-P`_ | _`SNXX`_ | `1` | `AMDS_CH_2` | _`V1`_ | _1_ | _160_ |
| _`LA-100-P`_ | _`SNXX`_ | `1` | `AMDS_CH_3` | _`W1`_ | _1_ | _160_ |

### Voltage Sensor Mappings

| Voltage Sensor | SN | Firmware AMDS Port Index $^\dagger$ | Firmware Voltage Sensor Index $^\ddagger$ | Inverter Bus / Terminal | Label on Bus Cable | Max Voltage (Vpk) |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| _`LEM LV 25-P`_ | _`SNXX`_ | `1` | `AMDS_CH_4` | _`Bus 1`_ | _`VDC1`_ | _500_ |

$\dagger, \ddagger$ - These indices are used in the [`amds_get_data(uint8_t port, amds_channel_e channel, int32_t *out)`](https://github.com/Severson-Group/AMDC-Firmware/blob/6eea3d6e4e5d0a44852ddd3233975ac0039c65a8/sdk/app_cpu1/common/drv/amds.c#L56) function as the AMDS port and sensor card channel numbers to read current and voltage data. See [the AMDS Interface article](https://docs.amdc.dev/getting-started/user-guide/amds-interface/index.html).

## Cabinet Grounding Connections

> [!Note]
> Provide a grounding diagram saved as a lightweight `.svg` file in `./images/`. Delete this note before committing.

<img src="./images/cabinet-name-grounding.svg">

## Related Issues / PRs

- _[Issue #XXX: Design and wire power electronics cabinet](https://github.com/Severson-Group/repo-name/issues/XXX)_
- _[PR #XXX: Add AMDC cabinet specification](https://github.com/Severson-Group/repo-name/pull/XXX)_
````

## Example AMDC Cabinet Specifications

Examples of `amdc-cabinet-specification.md` files in our various repositories:

- [BP6 Cabinet (`amb_unloader`)](https://github.com/Severson-Group/amb_unloader/blob/main/prototypes/bp6-cabinet/amdc-cabinet-specification.md) — Recommended reference for the Mermaid connection diagram, `Expansion Port` table, multi-AMDS current sensor mappings, and `.svg` cabinet grounding diagram.
- [Force Drive Cabinet (`nsf_pfi_bearingless`)](https://github.com/Severson-Group/nsf_pfi_bearingless/blob/main/prototypes/force-drive/amdc-cabinet-specification.md) — Example with custom Full Bridge Converters, `Expansion Port` table, both current and voltage sensor mappings, and a daisy-chain connection section.
- [AMB Characterization Cabinet (`amb_unloader`)](https://github.com/Severson-Group/amb_unloader/blob/main/prototypes/amb-char-cabinet/amdc-cabinet-specification.md) — Linear amplifier cabinet showing DAC voltage mapping, PWM relay enable/disable mapping, and an exported KiCad `.svg` schematic (note: predates the required `Expansion Port` table).

> [!Tip]
> Our cabinet guidelines evolve over time. If you find discrepancies between these examples and our guidelines here, please follow the guidelines as they are the most up to date.

## Related Issues / PRs

- [Issue #57: Create power electronics cabinet documentation instructions](https://github.com/Severson-Group/research-repo-template/issues/57)
