# pybamm-charging-demo
Why does a battery charge to 80% quickly... and then take forever to reach 100%?
import pybamm
import matplotlib.pyplot as plt

params = pybamm.ParameterValues("Prada2013")   # LFP cell
model = pybamm.lithium_ion.SPM()
experiment = pybamm.Experiment([
    "Discharge at 0.5C until 2.0 V",
    "Charge at 1C until 3.6 V",
    "Hold at 3.6 V until C/50",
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
