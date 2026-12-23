# pybamm-charging-demo
Why does a battery charge to 80% quickly... and then take forever to reach 100%?
# CC-CV charging simulation with PyBaMM

Why does the last 20% of charging take so long? This simulates a 5 Ah NMC cell
(Chen2020 parameters, SPM model) at 1C, then holds 4.2 V until the current
falls to C/50.

![charging graph](charging_graph.png)

## What it shows
- Constant current phase: about 49 min, roughly 80% of the cell
- Constant voltage phase: about 57 min for the last ~20%

## Code

```python
import pybamm
import matplotlib.pyplot as plt

params = pybamm.ParameterValues("Chen2020")
model = pybamm.lithium_ion.SPM()
experiment = pybamm.Experiment([
    "Discharge at 0.5C until 2.5 V",
    "Charge at 1C until 4.2 V",
    "Hold at 4.2 V until C/50",
])
sol = pybamm.Simulation(model, parameter_values=params, experiment=experiment).solve()

t = sol["Time [s]"].entries / 60
fig, ax = plt.subplots(2, 1, sharex=True)
ax[0].plot(t, sol["Terminal voltage [V]"].entries)
ax[0].set_ylabel("Voltage [V]")
ax[1].plot(t, sol["Current [A]"].entries)
ax[1].set_ylabel("Current [A]")
ax[1].set_xlabel("Time [min]")
plt.show()
```

## How to run
Open Google Colab, run `!pip install pybamm` in the first cell, then paste
and run the code above.

## Limits
A simplified single-cell simulation, not a real phone or EV battery.
