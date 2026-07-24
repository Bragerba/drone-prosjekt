# Drone Prosjekt

Autonomt drone-prosjekt med PX4-basert firmware, en Python companion computer,
simulering og dataanalyse.

## Mappestruktur

```
drone-prosjekt/
├── firmware/           # C++ / PX4
│   └── px4/
│       ├── modules/    # Egendefinerte PX4-moduler
│       └── boards/     # Board-spesifikk konfigurasjon
├── companion/          # Python companion computer
│   ├── src/companion/  # Kildekode (MAVLink, autonomi-logikk, sensorer)
│   ├── tests/          # Enhets- og integrasjonstester
│   └── scripts/        # Drift-/deploy-skript for companion-enheten
├── simulation/         # Simuleringsmiljø
│   ├── gazebo/         # Gazebo-modeller og -verdener
│   └── scenarios/      # Testscenarier / oppdragsdefinisjoner
├── analysis/           # Dataanalyse
│   ├── notebooks/       # Jupyter-notebooks
│   ├── data/            # raw/ og processed/ flightlogs, data (ignorert av git)
│   └── scripts/         # Analyse- og plotteskript
└── docs/               # Dokumentasjon
    ├── architecture/    # Systemarkitektur
    ├── hardware/         # Hardwarevalg og oppsett
    └── operations/       # Drifts- og flygeprosedyrer
```

## Komponenter

- **firmware/** – PX4-moduler skrevet i C++ som kjører på flightcontrolleren.
- **companion/** – Python-applikasjon som kjører på companion-datamaskinen
  (f.eks. Raspberry Pi / NVIDIA Jetson), snakker MAVLink med flightcontrolleren
  og håndterer høyere-nivå autonomi.
- **simulation/** – Gazebo-baserte simuleringsmiljøer for testing uten fysisk
  drone.
- **analysis/** – Notebooks og skript for analyse av flight logs og
  sensordata.
- **docs/** – Arkitektur-, hardware- og driftsdokumentasjon.

## Kom i gang

### Firmware (PX4)

```bash
cd firmware/px4
# Klon PX4-Autopilot som submodule/dependency og bygg egendefinerte moduler her
```

### Companion computer (Python)

```bash
cd companion
python3 -m venv .venv
source .venv/bin/activate
pip install -e .
```

### Simulering

```bash
cd simulation/gazebo
# Start ønsket verden/modell
```

### Analyse

```bash
cd analysis
pip install -r requirements.txt
jupyter lab notebooks/
```

## Lisens

TBD
