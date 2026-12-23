# 04 · Leaky integrate-and-fire neuron

**Question:** How fast does a simple model neuron fire when I inject a steady current, and does my simulation match the exact formula?

## Model

The membrane is treated as a leaky bucket. Injected current charges it, the leak pulls the voltage back to rest, and when the voltage reaches threshold the neuron spikes and resets.

| Parameter | Value |
|---|---|
| Resting potential (E_L) | -70 mV |
| Threshold | -50 mV |
| Reset | -70 mV |
| Membrane time constant (tau) | 20 ms (40 ms in the twist) |
| Membrane resistance (R) | 10 MΩ |
| Time step | 0.1 ms (Euler method) |
| Duration | 500 ms |

The smallest current that can ever make the neuron fire (the rheobase) follows from the gap between rest and threshold: 20 mV ÷ 10 MΩ = **2 nA**.

## Results

| Current | tau = 20 ms | tau = 40 ms |
|---|---|---|
| 1.5 nA | 0 spikes, settles at -55.0 mV | 0 spikes, settles at -55.0 mV |
| 2.0 nA | 0 spikes, settles at -50.0 mV | 0 spikes, settles at -50.0 mV |
| 2.5 nA | 15 spikes, **31.1 Hz** (theory 31.1 Hz) | 7 spikes, **15.6 Hz** (theory 15.5 Hz) |

![Integrate-and-fire, tau = 20 ms](04-Integrate-and-Fire-Neuron/04-Integrate-and-Fire-Neuron.jpg)

![Integrate-and-fire, tau = 40 ms](integrate_and_fire_tau40.png)

## Check

Simulated firing rates match the exact formula to within 0.1 Hz:

    rate = 1000 / (tau × ln(RI / (RI − 20)))    (Hz, with tau in ms and RI in mV)

Below threshold, the voltage settles at E_L + R×I, which also matches (-70 + 10×1.5 = -55 mV).

## My twist

I doubled the membrane time constant from 20 to 40 ms. The firing rate at 2.5 nA fell from 31.1 to 15.6 Hz, because the membrane charges more slowly. The threshold current stayed at 2 nA, because it depends only on the gap between rest and threshold, not on tau.

## Observations

At exactly 2.0 nA (the rheobase), the voltage settles at -50.0 mV, right at threshold, with no spikes in the 500 ms recorded. In theory it approaches threshold but never crosses it, so 2 nA is the knife edge between silence and firing.

## Limitations

- The spike is a rule (reach threshold, then reset), not a physical process. There are no ion channels in this model. Project 05 (Hodgkin-Huxley) replaces the rule with sodium and potassium channels.
- For a constant input, the neuron fires perfectly regularly (CV = 0), unlike real neurons.
- The simulation uses a simple Euler method with a 0.1 ms step, which is why 15.6 Hz differs slightly from the theoretical 15.5 Hz.
- Only a few input currents were tested.

## Files

- `integrate_and_fire.ipynb`: the notebook
- `integrate_and_fire_tau20.png`, `integrate_and_fire_tau40.png`: figures
