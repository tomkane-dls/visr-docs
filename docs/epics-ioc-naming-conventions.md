# EPICS IOC Naming Conventions

## 1. Format

```
<DOMAIN>-<TA>-<IOC-TYPE>-<NN>
```

| Field      | Length        | Rule                                                                                  | Example  |
|------------|---------------|---------------------------------------------------------------------------------------|----------|
| `DOMAIN`   | 5 characters  | Beamline or machine area, e.g. `BL` + 2-digit number + 1-letter suffix                | `BL01C`  |
| `TA`       | exactly 2     | Technical area (Section 3)                                                            | `DI`     |
| `IOC-TYPE` | 2 to 6        | Generic IOC type (Section 4) **or** specific IOC type (Section 5) | `CAM`    |
| `NN`       | exactly 2     | Instance number, zero-padded, starting at `01`                                        | `01`     |

**Examples**

| IOC name              | Reads as                                                        |
|-----------------------|-----------------------------------------------------------------|
| `BL01C-DI-CAM-01`     | Beamline 01C, diagnostics, camera IOC #1 (generic IOC type)      |
| `BL01C-DI-ARAVIS-01`  | The same camera with a specific IOC type (`ioc-adaravis`)         |
| `BL01C-DI-UVC-02`     | A second camera, a USB camera via `ioc-aduvc` (specific IOC type) |
| `BL01C-MO-PPMAC-01`   | Power PMAC via `ioc-pmac` (specific IOC type)                     |
| `BL01C-EA-EIGER-01`   | Eiger detector via `fastcs-eiger` (specific IOC type)             |

---

## 2. Domain (`DOMAIN`)

| Pattern   | Meaning                                    | Example  |
|-----------|--------------------------------------------|----------|
| `BLnnX`   | Beamline *nn*, suffix `X` (see below)      | `BL04I`  |
| `FEnnX`   | Front end for beamline *nn*                | `FE04I`  |
| `SRnnX`   | Storage-ring insertion device for beamline *nn* (e.g. undulator gap) | `SR04I`  |
| `SR`      | Storage ring (machine-wide)                | `SR-CS-FILL-01` |
| `BR`      | Booster ring                               |          |
| `LI`      | Linac                                      |          |
| `LB`      | Linac-to-booster transfer line             |          |
| `BS`      | Booster-to-storage-ring transfer line      |          |
| `CS`      | Control system (site-wide)                 | `CS-CS-MSTAT-01` |
| `MEnnX`   | Lab / test-rig domains (seen as `ME01D`)   | `ME01D`  |

**Beamline suffix letters:**

| Suffix | Meaning                                         | Example |
|--------|-------------------------------------------------|---------|
| `I`    | Insertion-device beamline                       | `BL03I` |
| `B`    | Bending-magnet beamline                         | `BL21B` |
| `J`    | Second branch of an `I` beamline                | `BL09J` |
| `K`    | Second branch / variant (e.g. k11)              | `BL11K` |
| `P`    | Prototype / test beamline                       | `BL47P` |

> `dodal` builds these prefixes as `BL` + number + first letter of the beamline name, and derives `SRnnX` / `FEnnX` the same way.

---

## 3. Technical Area (`TA`):

| Code | Technical area                         | Typical contents                                                     | Seen in dodal |
|------|----------------------------------------|----------------------------------------------------------------------|---------------|
| `AL` | Alignment / apertures                  | Slits, apertures (`AL-SLITS`, `AL-APTR`)                             | 47            |
| `CG` | Cryogenics                             | Cryostreams, cryocoolers (`CG-CSTRM`)                                | 4             |
| `CS` | Control system                         | Baton/supervisor, machine status, top-up (`CS-BATON`, `CS-FILL`)     | 5             |
| `DI` | Diagnostics                            | Cameras, OAVs, BPMs, photodiodes, current amps (`DI-CAM`, `DI-OAV`, `DI-XBPM`) | 56  |
| `EA` | Experimental area / end station        | Detectors, PandA, Zebra, sample environment, temperature control     | 170           |
| `MO` | Motion                                 | Motor controllers, tables, goniometers, DCM motion, ID gap           | 174           |
| `OP` | Optics                                 | Mirrors (VFM/HFM/KBM), monochromators (PGM/DCM), attenuators, CRLs   | 59            |
| `PS` | Personnel safety (PSS)                 | Hutch shutters, PSS interlocks (`PS-SHTR`, `PS-IOC`)                 | 8             |
| `RS` | Radiation safety / shielding           | Absorbers, beamstops (`RS-ABSB`)                                     | 6             |
| `VA` | Vacuum                                 | Gauges, pumps, valves, Omron vacuum PLCs (`VA-OMRON`)                | 3             |
| `PC` † | Power converters (magnet PSUs)       | Machine magnet supplies                                              | –             |
| `RF` † | Radio frequency                      | Cavities, amplifiers, LLRF                                           | –             |
| `TI` † | Timing                               | Event generators / receivers                                         | –             |
| `MP` † | Machine protection                   | MPS                                                                  | –             |

---

## 4. Generic IOC type (device class)

Use a generic IOC type when the name should describe **what the device is**, whatever software drives it.

### 4.1 Imaging and detectors

| Code     | Device class                                          | Usual TA   | In use as        |
|----------|-------------------------------------------------------|------------|------------------|
| `CAM`    | Camera (any interface)                                | DI, EA     | `DI-CAM`, `EA-CAM` |
| `OAV`    | On-axis viewer (sample-viewing camera)                | DI, EA     | `DI-OAV`, `EA-OAV` |
| `DET`    | Detector: area, photon-counting, scientific camera, fluorescence electronics, detector DAQ | EA | `EA-DET` |

### 4.2 Beam diagnostics and signals

| Code     | Device class                                          | Usual TA | In use as        |
|----------|-------------------------------------------------------|----------|------------------|
| `IAMP`   | Current / transimpedance amplifier, picoammeter       | DI, EA   | `DI-IAMP`, `EA-IAMP` |
| `XBPM`   | X-ray beam position monitor                           | DI       | `DI-XBPM`        |
| `QBPM`   | Quadrant BPM                                          | DI       | `DI-QBPM`        |
| `BPM`    | Electron BPM                                          | DI       | `DI-BPM`         |
| `DCCT`   | Beam-current transformer                              | DI       | `DI-DCCT`        |
| `PHDGN`  | Photodiode / photon diagnostic                        | DI       | `DI-PHDGN`       |
| `SCLR`   | Scaler / counter                                      | EA       | `EA-SCLR`        |
| `ADC`    | Analogue-to-digital converter                         | EA       | `EA-ADC`         |

### 4.3 Motion and triggering

| Code     | Device class                                          | Usual TA | In use as        |
|----------|-------------------------------------------------------|----------|------------------|
| `STEP`   | Motion controller (generic)                           | MO       | `MO-STEP` (e.g. `BL02J-MO-STEP-11` motion controller) |
| `STAGE`  | Multi-axis stage / positioning assembly               | MO       | `MO-STAGE`       |
| `HEX`    | Hexapod                                               | MO       | `MO-HEX`         |
| `GONIO`  | Goniometer                                            | MO       | `MO-GONIO`       |
| `ROBOT`  | Sample-changer robot                                  | MO, EA   | `MO-ROBOT`, `EA-ROBOT` |
| `SIM`    | Simulated motion                                      | MO       | `MO-SIM`         |
| `PANDA`  | PandABox                                              | EA, MO   | `EA-PANDA`, `MO-PANDA` |
| `ZEBRA`  | Zebra position compare / trigger box                  | EA       | `EA-ZEBRA`       |
| `SHTR`   | Shutter (fast or hutch)                               | EA, PS   | `EA-SHTR`, `PS-SHTR` |

### 4.4 Sample environment and plant

| Code     | Device class                                          | Usual TA | In use as        |
|----------|-------------------------------------------------------|----------|------------------|
| `TCTRL`  | Temperature controller                                | EA       | `EA-TCTRL`       |
| `CSTRM`  | Cryostream / gas-stream cooler                        | CG       | `CG-CSTRM`       |
| `BLOWR`  | Hot-air blower                                        | EA       | `EA-BLOWR`       |
| `PUMP`   | Syringe / HPLC / liquid pump                          | EA       | `EA-PUMP`        |
| `MAG`    | Magnet / magnet PSU at the end station                | EA       | `EA-MAG`         |
| `ENV`    | Other sample environment (spinners, cells…)           | EA       | `EA-ENV`         |
| `PSU`    | Power supply / power distribution                     | any      | `MO-PSU`         |

### 4.5 Legacy

| Code     | Meaning                                               | Notes            |
|----------|-------------------------------------------------------|------------------|
| `IOC`    | Multi-device IOC                                      | In use as `MO-IOC` and `PS-IOC`. Avoid for new IOCs |

---

## 5. Specific IOC type (image / driver)

Specific IOC types for distinguishing between driver, manufacturer, or model

### 5.1 epics-containers generic IOCs (`ghcr.io/epics-containers/ioc-*`)

| Image / repo             | What it drives                                     | Code     | In use | Generic type | Usual TA |
|--------------------------|----------------------------------------------------|----------|--------|---------|----------|
| `ioc-adaravis`           | GigE Vision / GenICam cameras (ADAravis)           | `ARAVIS` |        | `CAM`   | DI, EA   |
| `ioc-aduvc`              | USB UVC cameras (ADUVC)                            | `UVC`    |        | `CAM`   | DI, EA   |
| `ioc-adandor`            | Andor scientific cameras, SDK2                     | `ANDOR`  |        | `DET`   | EA       |
| `ioc-adandor3`           | Andor sCMOS cameras, SDK3                          | `ANDOR3` |        | `DET`   | EA       |
| `ioc-adsimdetector`      | areaDetector simulator                             | `SIMDET` |        | `DET`   | any      |
| `ioc-adzmq`              | ZeroMQ image-stream receiver (ADZMQ)               | `ADZMQ`  |        | `DET`   | EA       |
| `ioc-slsdetector`        | PSI SLS detectors (Jungfrau, Mythen)               | `SLSDET` |        | `DET`   | EA       |
| `ioc-xspress3`           | Quantum Detectors Xspress3                         | `XSP3`   |   ✓    | `DET` | EA   |
| `ioc-tetramm`            | CAENels TetrAMM picoammeter (quadEM)               | `TTRM`   |   ✓    | `IAMP` | DI, EA |
| `ioc-pmac`               | Delta Tau **Turbo** PMAC (Geobrick)                | `PMAC`   |   ✓    | `STEP` | MO  |
| `ioc-pmac`               | Delta Tau **Power** PMAC                           | `PPMAC`  |   ✓    | `STEP` | MO |
| `ioc-motorsim`           | Simulated motors                                   | `SIM`    |   ✓    | `SIM`  | MO    |
| `ioc-positioner`         | Positioner (named positions on motors)             | `POSN`   |        | `STAGE` | MO       |
| `ioc-zebra`              | Zebra trigger / position compare                   | `ZEBRA`  |   ✓    | `ZEBRA` | EA |
| `ioc-oxcryo`             | Oxford Cryosystems Cryostream models               | `OXCRYO` |        | `CSTRM` | CG       |
| `ioc-psc`                | DLS power-supply controllers                       | `PSC`    |        | `PSU`   | PC, any  |
| `ioc-lakeshore340` *(archived)* | Lakeshore 340 temperature controller        | `LS340`  |   ✓    | `TCTRL` | EA |
| `ioc-streamdevice`       | Serial/TCP instruments via StreamDevice protocols  | *device model*, e.g. `LOCUM` |        | *device's type* | any      |
| `ioc-modbus`             | Modbus instruments / PLCs                          | *device model* |        | *device's type* | any      |
| `ioc-opcua`              | OPC UA instruments / PLCs                          | *device model* |        | *device's type* | any      |
| `ioc-python`             | Simple Python soft IOCs                            | *device model* |        | *device's type* | any      |
| `ioc-generic`            | Developer / general-purpose container              | *device model* |        | *device's type* | any      |
| `ioc-thermofht6020a`     | Thermo FHT 6020A radiation monitor                 | `FHT`    |        | `?` | RS |
| `ioc-terminalserver`     | Terminal servers                                   | `TSERV`  |        | `?` | CS |

### 5.2 FastCS drivers (`DiamondLightSource/fastcs-*`)

| Repo                     | What it drives                                     | Code     | In use | Generic type | Usual TA |
|--------------------------|----------------------------------------------------|----------|--------|---------|----------|
| `fastcs-eiger`           | Dectris Eiger detectors                            | `EIGER`  |   ✓    | `DET` | EA  |
| `fastcs-jungfrau`        | PSI Jungfrau detector                              | `JFRAU`  |   ✓    | `DET` | EA  |
| `fastcs-odin`            | Odin detector DAQ (data writers, meta-writer)      | `ODIN`   |        | `DET`   | EA       |
| `fastcs-mythen`          | Dectris Mythen3 detector                           | `MYTHEN` |        | `DET`   | EA       |
| `fastcs-tristan`         | Tristan event-mode detector                        | `TRSTAN` |        | `DET`   | EA       |
| `fastcs-xspress`         | Xspress fluorescence electronics                   | `XSPRES` |        | `DET`   | EA       |
| `fastcs-gatan`           | Gatan K3 direct electron detector (via SerialEM)   | `GATAN`  |        | `DET`   | EA       |
| `genicam-fastcs`         | GenICam cameras                                    | `GENICM` |        | `CAM`   | DI, EA   |
| `fastcs-goniowl`         | Sample-pin detection for collision avoidance       | `GONOWL` |        | `OAV`   | EA       |
| `fastcs-flame`           | Ocean Optics Flame mini-spectrometer               | `FLAME`  |        | `DET` | EA       |
| `fastcs-ximc`            | Standa XIMC motion controllers                     | `XIMC`   |        | `STEP`  | MO       |
| `fastcs-thorlabs-mff`    | Thorlabs motorised filter flip mount               | `FLIP`   |   ✓    | `?` | EA, OP |
| `fastcs-wpi-micro4`      | WPI Micro4 / UltraMicroPump III syringe pump       | `MICRO4` |        | `PUMP`  | EA       |
| `fastcs-kds-legato`      | KDS Legato syringe pump                            | `LEGATO` |        | `PUMP`  | EA       |
| `fastcs-apc-pdu`         | APC power distribution unit                        | `APCPDU` |        | `PSU`   | any      |
| `fastcs-catio`           | EtherCAT I/O under TwinCAT (via ADS)               | *device model* |        | *device's type* | any      |
| `fastcs-bacnet`          | BACnet building / plant devices                    | *device model* |        | *device's type* | any      |
| `rtc6-fastcs`            | ScanLab RTC6 Ethernet laser controller             | `RTC6`   |        | `?` | EA |

### 5.3 Other images in common use

| Image                    | What it drives                                     | Code     | In use | Generic type | Usual TA |
|--------------------------|----------------------------------------------------|----------|--------|---------|----------|
| `PandABlocks-ioc` (Python) | PandABox                                         | `PANDA`  |   ✓    | `PANDA` | EA, MO |

---

## 6. Index of all codes

Every IOC-type code in this document, plus every device code found in dodal PV prefixes. Each generic IOC type is listed in bold, with its specific IOC types below it. `?` = no existing generic IOC type fits. ✓ = in use in dodal. ‡ = used only on b01-1. "rename →" = see §10.

| Code | Source / where seen | In use |
|------|---------------------|:------:|
| **`CAM`**: Camera | `DI-CAM`, `EA-CAM` | ✓ |
| &nbsp;&nbsp;└ `ARAVIS` | `ioc-adaravis` |  |
| &nbsp;&nbsp;└ `UVC` | `ioc-aduvc` |  |
| &nbsp;&nbsp;└ `GENICM` | `genicam-fastcs` |  |
| &nbsp;&nbsp;└ `WEB` | `DI-WEB` (i15_1 webcams) | ✓ |
| &nbsp;&nbsp;└ `DCAM` | `DI-DCAM` (b01_1, i11_1, p38); rename → `CAM` | ✓ |
| &nbsp;&nbsp;└ `DIFF`, `MAP`, `FLOAT` | `EA-DIFF`, `EA-MAP` (p45), `OP-FLOAT` (i13_1); rename → `CAM` | ✓ |
| **`OAV`**: On-axis viewer | `DI-OAV`, `EA-OAV` | ✓ |
| &nbsp;&nbsp;└ `GONOWL` | `fastcs-goniowl` |  |
| **`DET`**: Detector | `EA-DET` | ✓ |
| &nbsp;&nbsp;└ `ANDOR` | `ioc-adandor` |  |
| &nbsp;&nbsp;└ `ANDOR3` | `ioc-adandor3` |  |
| &nbsp;&nbsp;└ `SIMDET` | `ioc-adsimdetector` |  |
| &nbsp;&nbsp;└ `ADZMQ` | `ioc-adzmq` |  |
| &nbsp;&nbsp;└ `SLSDET` | `ioc-slsdetector` |  |
| &nbsp;&nbsp;└ `XSP3` | `ioc-xspress3` | ✓ |
| &nbsp;&nbsp;└ `EIGER` | `fastcs-eiger` | ✓ |
| &nbsp;&nbsp;└ `JFRAU` | `fastcs-jungfrau` | ✓ |
| &nbsp;&nbsp;└ `ODIN` | `fastcs-odin` |  |
| &nbsp;&nbsp;└ `MYTHEN` | `fastcs-mythen` |  |
| &nbsp;&nbsp;└ `TRSTAN` | `fastcs-tristan` |  |
| &nbsp;&nbsp;└ `XSPRES` | `fastcs-xspress` |  |
| &nbsp;&nbsp;└ `GATAN` | `fastcs-gatan` |  |
| &nbsp;&nbsp;└ `FLAME` | `fastcs-flame` (spectrometer) |  |
| &nbsp;&nbsp;└ `PILAT` | `EA-PILAT` (Pilatus) | ✓ |
| &nbsp;&nbsp;└ `FDS` | `EA-FDS` (b16 area detector) (check) | ✓ |
| **`IAMP`**: Current amplifier | `DI-IAMP`, `EA-IAMP` | ✓ |
| &nbsp;&nbsp;└ `TTRM` | `ioc-tetramm` / `EA-TTRM` | ✓ |
| &nbsp;&nbsp;└ `LOCUM` | `DI-LOCUM` | ✓ ‡ |
| **`XBPM`**: X-ray BPM | `DI-XBPM`, `EA-XBPM` | ✓ |
| &nbsp;&nbsp;└ `JBPM` | `EA-JBPM` (i15_1); rename → `XBPM` | ✓ |
| **`QBPM`**: Quadrant BPM | `DI-QBPM` | ✓ |
| **`BPM`**: Electron BPM | `DI-BPM` | ✓ |
| **`DCCT`**: Beam current | `SR-DI-DCCT` | ✓ |
| **`PHDGN`**: Photodiode | `DI-PHDGN` | ✓ |
| &nbsp;&nbsp;└ `PIN` | `EA-PIN` (PIN diode) | ✓ |
| **`SCLR`**: Scaler | `EA-SCLR`, `VA-SCLR` | ✓ |
| &nbsp;&nbsp;└ `8512` | `DI-8512` (i06_1); rename → `SCLR` | ✓ |
| &nbsp;&nbsp;└ `USER` | `EA-USER` (i06_1 scaler channel) (check) | ✓ |
| **`ADC`**: ADC | `EA-ADC` | ✓ |
| **`STEP`**: Motion controller | `MO-STEP` | ✓ |
| &nbsp;&nbsp;└ `PMAC` | `ioc-pmac` (Turbo PMAC) | ✓ |
| &nbsp;&nbsp;└ `PPMAC` | `ioc-pmac` (Power PMAC) | ✓ ‡ |
| &nbsp;&nbsp;└ `XIMC` | `fastcs-ximc` |  |
| &nbsp;&nbsp;└ `PI` | `MO-PI` (Physik Instrumente) | ✓ |
| &nbsp;&nbsp;└ `SMAR` | `MO-SMAR` (SmarAct) | ✓ |
| &nbsp;&nbsp;└ `ECC` | `EA-ECC` (attocube ECC) | ✓ |
| &nbsp;&nbsp;└ *assemblies* | see §6.1 | ✓ |
| **`STAGE`**: Multi-axis stage | `MO-STAGE` | ✓ |
| &nbsp;&nbsp;└ `POSN` | `ioc-positioner` |  |
| **`HEX`**: Hexapod | `MO-HEX` | ✓ |
| **`GONIO`**: Goniometer | `MO-GONIO` | ✓ |
| &nbsp;&nbsp;└ `SGON` | `MO-SGON` (Smargon) | ✓ |
| &nbsp;&nbsp;└ `VGON` | `MO-VGON` (vertical goniometer) | ✓ |
| &nbsp;&nbsp;└ `LSR` | `MO-LSR` (aithre); rename → `GONIO` | ✓ |
| **`ROBOT`**: Sample robot | `MO-ROBOT`, `EA-ROBOT` | ✓ |
| &nbsp;&nbsp;└ `LOC` | `EA-LOC` (robot sample location) (check) | ✓ |
| **`SIM`**: Simulated motion | `MO-SIM` | ✓ |
| &nbsp;&nbsp;└ `SIM` | `ioc-motorsim` | ✓ |
| &nbsp;&nbsp;└ `SIMC` | `MO-SIMC` (adsim) | ✓ |
| **`PANDA`**: PandABox | `EA-PANDA`, `MO-PANDA` | ✓ |
| &nbsp;&nbsp;└ `PANDA` | `PandABlocks-ioc` | ✓ |
| &nbsp;&nbsp;└ `PPANDA` | `MO-PPANDA`; rename → `PANDA` | ✓ ‡ |
| **`ZEBRA`**: Zebra | `EA-ZEBRA` | ✓ |
| &nbsp;&nbsp;└ `ZEBRA` | `ioc-zebra` | ✓ |
| **`SHTR`**: Shutter | `EA-SHTR`, `PS-SHTR` | ✓ |
| &nbsp;&nbsp;└ `FSHTR` | `EA-FSHTR` (fast shutter) | ✓ |
| **`TCTRL`**: Temperature controller | `EA-TCTRL` | ✓ |
| &nbsp;&nbsp;└ `LS336` | `EA-LS336` | ✓ |
| &nbsp;&nbsp;└ `LS340` | `ioc-lakeshore340` / `EA-LS340` | ✓ |
| &nbsp;&nbsp;└ `LINKM` | `EA-LINKM` (Linkam) | ✓ |
| &nbsp;&nbsp;└ `TEMPC`, `HPLC` | `EA-TEMPC` (i22), `EA-HPLC` (b21); rename → `LINKM` | ✓ |
| &nbsp;&nbsp;└ `LAKE` | `VA-LAKE` (i09); rename → `LS336` | ✓ |
| **`CSTRM`**: Cryostream | `CG-CSTRM`, `EA-CSTRM` | ✓ |
| &nbsp;&nbsp;└ `OXCRYO` | `ioc-oxcryo` |  |
| &nbsp;&nbsp;└ `CJET` | `EA-CJET` (Oxford CryoJet) | ✓ |
| **`BLOWR`**: Blower | `EA-BLOWR` | ✓ |
| &nbsp;&nbsp;└ `BLOW` | `EA-BLOW` (i11, i15_1); rename → `BLOWR` | ✓ |
| **`PUMP`**: Pump | `EA-PUMP` (Watson-Marlow) | ✓ |
| &nbsp;&nbsp;└ `MICRO4` | `fastcs-wpi-micro4` |  |
| &nbsp;&nbsp;└ `LEGATO` | `fastcs-kds-legato` |  |
| **`MAG`**: Magnet | `EA-MAG` | ✓ |
| &nbsp;&nbsp;└ `SMC` | `EA-SMC` (superconducting magnet PSU) | ✓ |
| &nbsp;&nbsp;└ `RHMA` | `EA-RHMA` (Halbach array) | ✓ |
| &nbsp;&nbsp;└ `MAGC` | `EA-MAGC` (i10_1); rename → `MAG` | ✓ |
| **`ENV`**: Sample environment | `EA-ENV` (spinner) | ✓ |
| &nbsp;&nbsp;└ `THAW` | `EA-THAW` (thawer) | ✓ |
| **`PSU`**: Power supply | `MO-PSU` | ✓ |
| &nbsp;&nbsp;└ `PSC` | `ioc-psc` |  |
| &nbsp;&nbsp;└ `APCPDU` | `fastcs-apc-pdu` |  |
| **`?`**: no existing generic IOC type fits |  |  |
| &nbsp;&nbsp;└ `FLIP` | `fastcs-thorlabs-mff` / `EA-FLIP` | ✓ ‡ |
| &nbsp;&nbsp;└ `VICI` | `EA-VICI` | ✓ |
| &nbsp;&nbsp;└ `GIR` | `EA-GIR` (b21); rename → `VICI` | ✓ |
| &nbsp;&nbsp;└ `OMRON` | `VA-OMRON` | ✓ |
| &nbsp;&nbsp;└ `FHT` | `ioc-thermofht6020a` |  |
| &nbsp;&nbsp;└ `RTC6` | `rtc6-fastcs` |  |
| &nbsp;&nbsp;└ `TSERV` | `ioc-terminalserver` |  |
| &nbsp;&nbsp;└ `BATON`, `FILL`, `MSTAT` | `CS-BATON`, `SR-CS-FILL`, `CS-CS-MSTAT` | ✓ |
| &nbsp;&nbsp;└ `FDBK`, `FLUX`, `EAN` | `EA-FDBK`, `EA-FLUX`/`MO-FLUX`, `DI-EAN` | ✓ |
| &nbsp;&nbsp;└ `STAT`, `IDD`, `IDU` | `OP-STAT`, `OP-IDD`, `OP-IDU` | ✓ |
| &nbsp;&nbsp;└ `SERVC` | `SRnnX-MO-SERVC` (30 uses) | ✓ |
| **`IOC`**: Legacy multi-device | `MO-IOC`, `PS-IOC` | ✓ |

---

## 7. Anomalies

### 7.1 FastCS repositories named the wrong way around

| Current          | Rename to        |
|------------------|------------------|
| `rtc6-fastcs`    | `fastcs-rtc6`    |
| `genicam-fastcs` | `fastcs-genicam` |

### 7.2 dodal prefixes that break the format

| dodal file              | Current prefix                  | Issue                                          | Fix                              |
|-------------------------|---------------------------------|------------------------------------------------|----------------------------------|
| `i10`, `i10_1`, `i10_shared` | `-AL-SLITS-`               | Number appended inside the device class        | Pass full prefix with `NN`       |
| `i10`                   | `ME01D-MO-APTR-0`               | Last digit of `NN` appended inside the device class | Pass full prefix with `NN`  |
| `i10`                   | `ME01D-EA-IAMP`                 | No `NN`                                        | Pass full prefix with `NN`       |
| `i06_1`                 | `-EA-SMC`                       | No `NN`                                        | Pass full prefix with `NN`       |
| `i06_1`                 | `-DI-8512-02`                   | Model number used as code                      | `-EA-SCLR-02`                    |
| test fixture `apple2`   | `BLXX-EA-DET-007`               | 3-digit `NN`                                   | `-01`                            |

### 7.3 Code doesn't match the device

| dodal file | Current     | Device is            | Suggested    |
|------------|-------------|----------------------|--------------|
| `p45`      | `EA-DIFF`   | Aravis camera        | `EA-CAM`     |
| `p45`      | `EA-MAP`    | Aravis camera        | `EA-CAM`     |
| `i13_1`    | `OP-FLOAT`  | Aravis camera        | `OP-CAM` or `DI-CAM` |
| `b21`      | `EA-HPLC`   | Linkam3              | `EA-LINKM`   |
| `aithre`   | `MO-LSR`    | Goniometer           | `MO-GONIO`   |
| `i15_1`    | `EA-JBPM`   | TetrAMM used as XBPM | `DI-XBPM`    |

### 7.4 One device type, several codes

| Device type          | Codes in use                                              | Suggested single code |
|----------------------|-----------------------------------------------------------|-----------------------|
| Blower               | `EA-BLOW` (i11, i15_1), `EA-BLOWR` (i15_1)                | `BLOWR`               |
| Linkam stage         | `EA-LINKM` (p38), `EA-TEMPC` (i22), `EA-HPLC` (b21)       | `LINKM`               |
| Lakeshore 336        | `EA-LS336` (i16), `VA-LAKE` (i09)                         | `LS336`               |
| VICI valve           | `EA-VICI` (b21), `EA-GIR` (b21)                           | `VICI`                |
| Magnet               | `EA-MAG`, `EA-MAGC` (i10_1)                               | `MAG`                 |
| PandA                | `EA-PANDA`, `MO-PANDA`, `MO-PPANDA` (b01_1)               | `PANDA`               |
| Backlight            | `DI-LED`, `MO-BL`, `EA-BL`, `EA-BLIT`                     | one code, to agree    |
| Sample manipulator   | `EA-SM`, `EA-SMPL`, `MO-SM`, `MO-SMPM`, `MO-HSMPM`, `MO-SAMP` | one code, to agree |
| Filter               | `MO-FILT` (i19_optics), `MO-FLTR` (i03, i04)              | one code, to agree    |
| Aperture             | `AL-APTR`, `MO-APTR`, `MO-MAPT`                           | `AL-APTR`             |
| Absorber             | `RS-ABSB`, `MO-ABSB`, `OP-ABSB`                           | `RS-ABSB`             |

### 7.5 Wrong technical area

| dodal file     | Current      | Suggested    |
|----------------|--------------|--------------|
| `i22`, `p38`   | `EA-XBPM`    | `DI-XBPM`    |
| `i09`          | `VA-SCLR`    | `EA-SCLR`    |
| `i03`          | `EA-CSTRM`   | `CG-CSTRM`   |
| `i03`          | `EA-CJET`    | `CG-CJET`    |
| `i09`          | `VA-LAKE`    | `EA-LS336` (check: may be a vacuum cryostat) |
