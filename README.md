# pybamm-charging-demo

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
## How to read this graph

The graph shows one battery being emptied, then refilled, over about 3.8 hours.
The top panel shows the battery's **voltage** (its "push", in volts, V).
The bottom panel shows the **current** (how fast electricity flows, in amps, A).
The sign of the current only tells us the direction:
**positive = battery is giving out electricity (discharging),
negative = electricity is flowing in (charging).**

### Step 1: Emptying the battery (0 to 120 min)
The current is a steady +2.5 A, so the battery is being used.
As it empties, the voltage slowly falls from about 4.1 V to 2.5 V.
We empty it on purpose so we have something to recharge.

### Step 2: Fast charging (about 120 to 169 min)
The current switches to -5 A (charging, twice as fast as the discharge) and stays constant.
The voltage climbs until it reaches 4.2 V, the safe upper limit for this battery.
This step takes about 49 minutes and fills roughly 80% of the battery.

### Step 3: Slow top-up (about 169 to 226 min)
The charger now keeps the voltage fixed at 4.2 V (the flat line in the top panel).
The current falls on its own, from -5 A toward zero, because the battery is
almost full and has less room for more.
This last part takes about 57 minutes for the remaining ~20%.

### The takeaway
Charging is fast at first and slow at the end, and that is not the charger being
lazy. It is the battery filling up. It is also why a phone shows "80%" quickly and
then takes much longer to reach 100%.

*This is a simplified computer simulation of one battery cell, not a real phone.*
