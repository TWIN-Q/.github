<div align="center">

# TWIN-Q
### National Center for Quantum Computing · Israel

[🌐 Website](https://centers.weizmann.ac.il/twin-q/) · [📦 All repositories](https://github.com/orgs/TWIN-Q/repositories)

</div>

---

## About

This organization hosts open-source **Python drivers and GUIs for laboratory instruments** used in TWIN-Q quantum computing experiments.
Each repository controls one instrument family and is self-contained, so you can install only the ones your setup needs.

**Jump to:** [📊 Monitoring & logging](#-lab-monitoring--logging) · [🔦 Lasers](#-lasers--laser-locking) · [🎯 Positioning](#-positioning--piezo-control) · [📈 Oscilloscopes](#-oscilloscopes) · [〰️ Signal generation](#️-signal-generation) · [📡 Spectrum analysis](#-spectrum-analysis) · [🧰 Lab electronics](#-modular-lab-electronics)

---

## 📊 Lab monitoring & logging

| Repository | Instruments | What it does |
|---|---|---|
| [**MoleQuLog**](https://github.com/TWIN-Q/MoleQuLog) 🔒 | Environment sensors, wavemeters, laser and TEC controllers, frequency comb, atomic clock, vacuum gauges and pumps, cryogenic temperature controllers | Stand-alone Windows app (with GUI) that reads lab instruments live and logs them to an InfluxDB server. Configured through a single `.toml` file and easy to extend with new instrument classes |

<sub>🔒 Private repository, visible to organization members only.</sub>

## 🔦 Lasers & laser locking

| Repository | Instrument | What it does |
|---|---|---|
| [**toptica-dlcpro-control**](https://github.com/TWIN-Q/toptica-dlcpro-control) | Toptica DLC pro | Driver and GUI for the DLC pro diode laser controller |
| [**toptica-digilock-110-control**](https://github.com/TWIN-Q/toptica-digilock-110-control) | Toptica DigiLock 110 | Control library for the DigiLock 110 locking module over TCP/IP (RCI) |
| [**srs-ldc500-control**](https://github.com/TWIN-Q/srs-ldc500-control) | SRS LDC501 / LDC502 | Control library for SRS laser diode controllers over RS-232 |

## 🎯 Positioning & piezo control

| Repository | Instrument | What it does |
|---|---|---|
| [**Thorlabs_Motion_Control**](https://github.com/TWIN-Q/Thorlabs_Motion_Control) | Thorlabs motion controllers | Drivers, wrappers and examples for Thorlabs motion-control hardware |
| [**Thorlabs_MDT**](https://github.com/TWIN-Q/Thorlabs_MDT) | Thorlabs MDT693A/B, MDT694B | Library and GUI for piezo voltage controllers |
| [**newport-8742-picomotor**](https://github.com/TWIN-Q/newport-8742-picomotor) | Newport / New Focus 8742 | Control interface for Picomotor controllers |

## 📈 Oscilloscopes

| Repository | Instrument | What it does |
|---|---|---|
| [**keysight-dsox1200-control**](https://github.com/TWIN-Q/keysight-dsox1200-control) | Keysight InfiniiVision 1200 X (DSOX1202/1204, EDUX1052) | Driver and GUI |
| [**tektronix-tds2024c-control**](https://github.com/TWIN-Q/tektronix-tds2024c-control) | Tektronix TDS2024C / TDS2000B | Driver and qtpy/pyqtgraph GUI over USB |

## 〰️ Signal generation

| Repository | Instrument | What it does |
|---|---|---|
| [**keysight-33600a-control**](https://github.com/TWIN-Q/keysight-33600a-control) | Keysight 33600A | Standalone control library for the waveform generator |
| [**rigol-dg4162-control**](https://github.com/TWIN-Q/rigol-dg4162-control) | Rigol DG4000 series | Function / arbitrary waveform generator control via SCPI (pyvisa) |

## 📡 Spectrum analysis

| Repository | Instrument | What it does |
|---|---|---|
| [**rigol-dsa815-python**](https://github.com/TWIN-Q/rigol-dsa815-python) | Rigol DSA815 | Python interface for the spectrum analyzer |

## 🧰 Modular lab electronics

| Repository | Instrument | What it does |
|---|---|---|
| [**srs-sim900-control**](https://github.com/TWIN-Q/srs-sim900-control) | SRS SIM900 mainframe + SIM9xx modules | Control library for SIM960 PID, SIM928 voltage source, SIM970 voltmeter, SIM980 summing amp, SIM922 temperature monitor, SIM910 preamp and more |

---

## Getting started

```bash
git clone https://github.com/TWIN-Q/<repository-name>.git
cd <repository-name>
pip install -r requirements.txt   # see each repo's README for exact steps
```

Each repository has its own README with hardware connection details, examples, and (where available) a GUI launcher.

## Contributing

Issues and pull requests are welcome. Please open them in the repository for the instrument concerned.

<div align="center">
<sub>All libraries are written in Python · Most are MIT-licensed. Check each repository's license.</sub>
</div>
