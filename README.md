# Refrigeration model

This repository holds the thermal model of the frozen compartment of a multi-compartment delivery vehicle presented in "Reducing the Carbon Footprint of Multi-Compartment Vehicles: A Dynamic Refrigeration Model for Sustainable Distribution". It covers Section 2.2 of the paper, *Estimation of Refrigeration Emissions*, and the door-opening example of Section 4.2.

The notebook `refrigeration_model.ipynb` contains:

- **The thermal model.** The frozen compartment is a nine-node resistance-capacitance network, with nodes for the inside air, seven wall layers and the cargo. Warm, humid air enters through the side door, driven by buoyancy, and a strip curtain reduces that flow. Moisture freezes as frost inside. The refrigeration unit runs on a thermostat, and the heat it removes is converted to diesel and CO2eq.
- **Validation.** The model is compared with the CFD results of Hwang et al. (2025) and the side-door measurements of Tso et al. (2002), and the strip-curtain effectiveness is calibrated on the latter.
- **The refrigeration emission coefficients used by the routing model:**
  - T2, pull-down: `SC_l`;
  - T3, closed-door holding: `pi_l`;
  - T4, door openings: `Gamma_ld(r) = a_ld + b_ld * r`.
- **A check.** Every value reported in the paper is recomputed and compared with the printed value.

No input data are needed. All parameters are set in Section 1 of the notebook, together with their literature sources.

## Running it

```
pip install -r requirements.txt
jupyter notebook refrigeration_model.ipynb
```

Run all cells. This takes about one minute. The notebook is stored with its outputs, so you can also read it without running it.

To see how the coefficients change with the conditions, change a parameter in Section 1 and run the notebook again. Examples are the outside temperature `T_OUTSIDE`, the body U-value `U_BODY`, the curtain effectiveness `CURTAIN_E` and the door-open time `DOOR_OPEN_PER_PALLET_MIN`.

## Outputs (`outputs/`)

| File | Content |
|---|---|
| `refrigeration_coefficients_T2_T3.csv` | Holding load, `pi_l`, pull-down energy, `SC_l` and pull-down time per configuration |
| `door_openings_simulated_T4.csv` | The 50 simulated door openings, given as (configuration, pallets delivered d, load on arrival r) and their kg CO2eq |
| `door_coefficients_T4.csv` | The linear fit `a_ld`, `b_ld` and its maximum error |
| `B_validation_tso_curtain.csv` | Calibration of the strip-curtain effectiveness E |
| `door_event_one_pallet.csv` | Heat balance of one 2-min opening per configuration |
| `B_validation_hwang.png`, `B_door_event.png`, `B_coefficients.png` | Figures |

## Requirements

Python 3.10 or later, with numpy, scipy, pandas and matplotlib.
