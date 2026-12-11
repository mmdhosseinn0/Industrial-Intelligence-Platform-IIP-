# Industrial-Intelligence-Platform-IIP-
# Industrial Intelligence Platform (IIP)

*Engineering Intelligence for Smarter Industries*

A modular Python platform that combines **process engineering calculations, production analytics, energy management, explainable ML, a PLC simulator, what-if optimisation, a digital-twin prototype and automated engineering reports** in one Streamlit dashboard.

The MVP ships with a **fully simulated** mozzarella plant (nominal 10,000 kg milk/day). The core is industry-neutral and designed to be extended to other process industries (dairy, food, chemicals, pharma, water treatment).

![Dashboard preview](docs/images/dashboard_preview.png)
*Preview rendered with matplotlib from the simulated data set (not a Streamlit screenshot).*

> **All plant data in this repository is SIMULATED** and labelled `SIMULATED` in the database, dashboard and reports. Coefficients used by the simulator (electricity, water, rejects, rated capacities, tariffs, prices) are illustrative assumptions, not measurements.

---

## Features

| Module | What it does |
|---|---|
| **Process Engineering** | Mass and fat balance (Van Slyke cheese yield), sensible heat duty, steam demand, LMTD and heat-transfer area, Darcy–Weisbach pressure drop, capacity, yield, efficiency. Every result carries formula, units, inputs, assumptions and warnings. |
| **Production Intelligence** | Line and equipment OEE (Availability × Performance × Quality), shift comparison, bottleneck detection, downtime Pareto, efficiency-drop detection, daily/weekly/monthly trends. |
| **Energy Management** | Specific energy consumption, energy cost (user tariffs), robust anomaly detection, shift comparison, quantified saving opportunities. |
| **AI Predictive Analytics** | IsolationForest anomalies, Ridge production forecast, logistic-regression predictive maintenance, trend analysis, equipment-condition forecast. Each model returns a *model card* (algorithm, inputs, target, metrics, limitations, uncertainty) and an explicit **reliable / not reliable** verdict. |
| **Industrial Automation** | Stand-alone PLC simulator (tank-level hysteresis control, heater PI control, dry-run interlock, alarms). Setpoint changes require **named-operator approval**. OPC UA data-source interface prepared. |
| **R&D Laboratory** | Versioned formulations, experiments, results, comparison and parameter-effect analysis (SQLite-backed). |
| **Process Optimization** | What-if scenarios (waste reduction, energy reduction, equipment capacity increase) reported as **ranges** with explicit assumptions and limitations. |
| **Digital Twin** | Process graph linked to operating data; compares measurements with model expectations (set-point, mass-balance cheese output) and raises residual flags. |
| **Engineering Reporting** | 7 PDF + Excel report types (process performance, production, energy, waste, equipment, optimisation, engineering calculation) with date, units, method, assumptions and data source. |

## Quick start

```bash
git clone https://github.com/<your-user>/industrial-intelligence-platform.git
cd industrial-intelligence-platform
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt

python run.py                      # seeds data/iip.db and launches the dashboard
```

Other commands:

```bash
python run.py init-db --force      # regenerate the simulated database
python run.py reports              # write all 7 PDF + Excel reports to reports/
python run.py test                 # run the test suite (also: python -m pytest)
```

Requires Python 3.10+ (developed on 3.12).

## Project structure

```
app/            Streamlit UI (main.py = Factory Overview, pages/ = 9 further pages)
core/           calculation_engine, process_engine, optimization_engine, data_engine
modules/        process_engineering, production_intelligence, energy_management, ai_analytics,
                automation, rd_lab, digital_twin, reporting
simulation/     factory_simulator, sensor_simulator, plc_simulator
database/       models (DDL), database helpers, seed
tests/          unit, consistency and smoke tests
docs/           architecture, methodology, data dictionary, API, user guide, roadmap, test report
```

Modules do not import each other; they communicate through `core/` and plain DataFrames.

## Documentation

`docs/SYSTEM_ARCHITECTURE.md` · `docs/ENGINEERING_METHODOLOGY.md` · `docs/DATA_DICTIONARY.md` · `docs/API_DOCUMENTATION.md` · `docs/USER_GUIDE.md` · `docs/TEST_REPORT.md` · `docs/DEVELOPMENT_ROADMAP.md` · `docs/IIP_Technical_Engineering_Documentation.pdf`

## Engineering notes

- Cheese yield uses the classical **Van Slyke** form `Y = (r_f·F + C − c_l)·k / (1 − w)` with default factors; calibrate on plant data before relying on it.
- Default physical properties (cp, density, viscosity, steam h_fg) are typical orders of magnitude; replace them with measured values.
- OEE *performance* uses the bottleneck's rated capacity as ideal rate (assumed).
- Energy "efficiency %" is intentionally **not** computed because no theoretical minimum is defined.
- No external standard or literature value is claimed beyond what is stated in the methodology document.

## Testing

66 automated tests cover calculation functions against hand/analytic values, input validation, mass-balance closure, data consistency between simulator, database, dashboard layer and reports, every module, PDF/Excel generation, and a headless smoke run of all 10 dashboard pages.

```bash
python run.py test        # stdlib runner
python -m pytest          # pytest (same test files)
```

## Current status and known limitations

| Area | Status |
|---|---|
| Calculations, KPIs, energy, optimisation, reports, R&D, PLC simulator, twin logic | Implemented and tested |
| AI models | Implemented. On the demo data, the anomaly model (precision/recall < 0.5) and the production forecast (does not beat a seasonal-naive baseline) are flagged **not reliable**; predictive maintenance passes its criterion but is optimistic because the simulated failure precursor is deterministic. |
| Dashboard | Implemented. Tests execute the pages against fake Streamlit/Plotly modules; browser rendering still needs manual verification. |
| OPC UA | Interface only — **not implemented** |
| Persistence | stdlib `sqlite3` (SQLAlchemy not used yet) |
| Real plant data | Not included; no real-world validation performed |

## Roadmap

1. Verify and polish the UI in real Streamlit/browser sessions.
2. Import real plant data (CSV/historian) and calibrate yield factors, h_fg and rated capacities.
3. Implement the OPC UA client with security configuration and a validated tag map.
4. SQLAlchemy models, authentication, Docker image.
5. P&ID/3D-linked digital twin; more failure history for predictive maintenance.

## License

Add a `LICENSE` file of your choice (e.g. MIT) before publishing.
