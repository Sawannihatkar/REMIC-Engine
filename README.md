# REMIC Engine

This project is a small Python/Jupyter workflow for projecting REMIC cash flows from a YAML-defined deal structure. It reads the deal configuration from [config.yaml](config.yaml), runs the projection logic in [main.ipynb](main.ipynb), and writes an Excel output file.

## What this project does

- Models a simplified REMIC deal with multiple collateral groups and tranches
- Supports fixed, accrual, floater, and inverse-floater structures
- Applies basic principal waterfall logic and interest-rate assumptions
- Produces an Excel workbook with the projected results

## Project files

- [config.yaml](config.yaml): deal definition, tranche setup, waterfall rules, and scenario assumptions
- [main.ipynb](main.ipynb): notebook containing the projection logic
- [remic_2025-21_projection.xlsx](remic_2025-21_projection.xlsx): generated output workbook

## Configuration assumptions

The current setup is a demo-style example, not a production-grade collateral tape. Important assumptions include:

- Deal-level inputs such as settlement date, pay day, benchmark, and term assumptions are defined in [config.yaml](config.yaml)
- Collateral balances, pass-through rates, WAC, and tranche terms are configured per group
- Principal waterfall rules are defined explicitly in the YAML file
- The SOFR, CPR, and PSA assumptions in the scenario section are simplified demo values

If you want to use real market data, replace the demo collateral assumptions and scenario inputs in [config.yaml](config.yaml) with your own values.

## Requirements

Install the Python packages below:

```bash
pip install pyyaml pandas openpyxl
```

## How to run

1. Open [main.ipynb](main.ipynb) in Jupyter or VS Code Notebook mode.
2. Run all cells in order.
3. The notebook will load [config.yaml](config.yaml) and generate the Excel file [remic_2025-21_projection.xlsx](remic_2025-21_projection.xlsx).

## Notes

- This is intended as a transparent example of REMIC cash-flow projection logic.
- The current model is best suited for educational use or prototyping.
- For a real valuation workflow, you would typically swap in a real pool tape and refine the assumptions.
