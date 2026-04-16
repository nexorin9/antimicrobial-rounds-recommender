# Antimicrobial Rounds De-escalation Recommendation Ledger

## Project Background

Antimicrobial Stewardship (AMS) is an important component of hospital quality management. According to the "Guidelines for Clinical Application of Antimicrobial Drugs" and DRG/DIP cost control requirements, clinical pharmacists need to provide de-escalation medication recommendations for patients with severe infections during rounds.

This tool generates rounds recommendation ledgers based on ward antimicrobial susceptibility data (WHONET format) and an antimicrobial de-escalation rule base, using a **Constraint Satisfaction Problem (CSP) solver**. The system enumerates which first-line drugs should be de-escalated to second-line due to resistance, outputting a Ledger for clinical pharmacists' rounds use.

**Core Features**:
- Pure CSP rule engine, **no LLM hallucination risk**
- Supports WHONET format susceptibility data import
- Configurable ward resistance rate thresholds
- CLI and Web dual modes

## Technical Architecture

- **CSP Solver**: python-constraint
- **Data Processing**: pandas
- **CLI**: Click
- **Web**: Flask + Bootstrap5

## Directory Structure

```
antimicrobial-rounds-recommender/
├── data/                  # WHONET data files
├── src/                   # Source code
│   ├── antibiotics.py      # Antimicrobial rule base
│   ├── ward_config.py      # Ward configuration
│   ├── csp_solver.py       # CSP solver
│   ├── models.py           # Data models
│   ├── whonet_reader.py     # WHONET data reader
│   ├── recommendation_engine.py  # Recommendation engine
│   ├── ledger.py           # Ledger output
│   ├── cli.py              # CLI entry point
│   ├── app.py              # Web entry point
│   └── __main__.py         # Main entry point
├── templates/             # Web templates
├── requirements.txt
└── README.md
```

## Usage

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Generate Mock Data

```bash
python data/generate_mock_whonet.py
```

### CLI Mode

```bash
# View ward recommendation ledger
python -m src.cli ledger --ward ICU

# Generate patient de-escalation recommendation
python -m src.cli recommend --patient-id P001 --ward ICU

# Export ledger to CSV
python -m src.cli ledger --output ledger.csv --format csv
```

### Web Mode

```bash
python -m src --mode web
# Visit http://127.0.0.1:5000/
```

## WHONET Data Format

| Field | Description |
|------|------|
| Ward_ID | Ward code |
| Bacteria | Bacteria name |
| Antibiotic | Antimicrobial drug |
| S/I/R | Susceptible/Intermediate/Resistant |
| Date | Culture date |

## Ledger Output Format

The Ledger contains:
- Patient ID
- Bacteria
- Recommended drugs (with rationale)
- Not recommended drugs (with reason)
- Suggested actions

## Applicable Scenarios

- Clinical pharmacist rounds de-escalation medication reference
- ICU/Respiratory/General Surgery ward susceptibility management
- AMS antimicrobial stewardship data support

---

## Support the Author

If you find this project helpful, feel free to buy me a coffee! ☕

![Buy Me a Coffee](buymeacoffee.png)

**Buy me a coffee (crypto)**

| Chain | Address |
|-------|---------|
| BTC | `bc1qc0f5tv577z7yt59tw8sqaq3tey98xehy32frzd` |
| ETH / USDT | `0x3b7b6c47491e4778157f0756102f134d05070704` |
| SOL | `6Xuk373zc6x6XWcAAuqvbWW92zabJdCmN3CSwpsVM6sd` |
