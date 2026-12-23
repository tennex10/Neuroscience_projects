# 05 · Hodgkin-Huxley neuron

**Question:** What is the smallest steady current that makes the Hodgkin-Huxley neuron fire repeatedly, and does the model reproduce a real action potential?

## Model

Unlike Project 04, the spike is not a rule. The membrane has three currents (Na⁺, K⁺ and a leak), and the Na⁺ and K⁺ channels have voltage-dependent gates:

- **m** (fast Na⁺ activation) and **h** (slow Na⁺ inactivation): the Na⁺ conductance is g_Na × m³ × h
- **n** (slow K⁺ activation): the K⁺ conductance is g_K × n⁴

Each gate's open fraction changes as dx/dt = a(V) × (1 − x) − b(V) × x. The spike emerges from these gates interacting with the voltage.

| Parameter | Value |
|---|---|
| Membrane capacitance (C) | 1 µF/cm² |
| Max conductances (g_Na, g_K, g_L) | 120, 36, 0.3 mS/cm² |
| Reversal potentials (E_Na, E_K, E_L) | +50, -77, -54.387 mV |
| Time step | 0.01 ms (Euler method) |
| Duration | 200 ms, with the current switched on at 20 ms |

Squid giant axon parameters at 6.3 °C.

## Results

| Quantity | Result |
|---|---|
| Resting potential | -65.0 mV |
| Sustained firing starts at | about 6.2 µA/cm² |
| Firing rate at 10 µA/cm² | 70 Hz |
| Firing rate at 20 µA/cm² | 90 Hz |
| Peak of first spike | 40.7 mV (E_Na is 50 mV) |

![Hodgkin-Huxley neuron: voltage trace, gate variables and f-I curve](05-Hodgkin-Huxley-Neuron.jpg)

## Check

- The spike peaks near +40 mV, just under E_Na = +50 mV. The spike heads toward E_Na, but K⁺ channels open and cut it off first.
- The gates act in the textbook order: m rises first (Na⁺ opens), then h falls (Na⁺ inactivates) and n rises (K⁺ opens). This matches the middle panel.
- The onset of repetitive firing, about 6.2 µA/cm², agrees with the roughly 6 µA/cm² usually reported for this model.
- The resting potential of -65.0 mV matches the classic model, but this is partly built in: E_L is fitted so that the net current is zero at -65 mV.

## My twist

I raised E_K from -77 to -72 mV, to mimic a rise in extracellular K⁺ (hyperkalemia).

| E_K | Resting potential | Current for sustained firing | Na⁺ channels available at rest (h) | Peak of later spikes |
|---|---|---|---|---|
| -77 mV (normal) | -65.0 mV | 6.2 µA/cm² | 0.60 | 31.0 mV |
| -72 mV | -63.1 mV | 3.2 µA/cm² | 0.53 | 27.2 mV |

Raising E_K by 5 mV depolarized the resting potential by about 2 mV and roughly halved the current needed for sustained firing, because the cell sat closer to threshold. But spikes late in the train became smaller, because depolarization inactivates more Na⁺ channels (h at rest fell from 0.60 to 0.53). So the neuron became easier to fire but its spikes became weaker.

Pushing further:

- At E_K = -68 mV, rest is -60.8 mV, firing starts at 0.3 µA/cm², and later spikes peak at only 21.9 mV.
- At E_K = -65 mV, the neuron fires spontaneously with no injected current, and later spikes peak at only 15.8 mV.

This is consistent with the clinical picture, where mild hyperkalemia first raises excitability and severe hyperkalemia weakens action potentials. A single-compartment squid-axon model cannot show conduction block itself, only smaller spikes.

## Observations

- The first spike peaks at 40.7 mV, but later spikes peak at about 31 mV. The first spike starts with all Na⁺ channels at their resting availability (h = 0.60). Between later spikes, h only recovers to about 0.46, so fewer Na⁺ channels are available.
- The f-I curve jumps from zero to 50 Hz within 0.1 µA/cm² of the onset (10 Hz at 6.2, 50 Hz at 6.3). The model cannot fire slowly, unlike the integrate-and-fire neuron in Project 04.
- Below onset, a step in current still causes one or two spikes at the start, then silence. The code counts only spikes in the last 100 ms, so it measures sustained firing.
- The small dips in the f-I curve (for example near 8.5 and 14 µA/cm²) are most likely a counting artefact. The rate comes from spikes in a 100 ms window, so it moves in steps of 10 Hz.

## Limitations

- This is a squid giant axon at 6.3 °C, not a human neuron at body temperature.
- It is a single compartment with no dendrites and no axon length.
- The Euler method with a 0.01 ms step is a simple approximation.
- Firing rate is estimated from a 100 ms window, so its resolution is 10 Hz.
- The twist sets E_K by hand. I did not compute it from ion concentrations with the Nernst equation, and changing E_K alone leaves every other parameter fixed.
- With the changed E_K, the simulation still starts at -65 mV, so a single start-up spike appears before the cell settles to its new resting potential. Rest values were measured after settling.
- Currents above 20 µA/cm² were not tested, so depolarization block is not shown.

## Files

- `hodgkin_huxley.ipynb`: the notebook
- `hodgkin_huxley.png`: figure
