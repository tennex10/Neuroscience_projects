# 06 · f-I curve: two model neurons compared

**Question:** How does firing rate grow with input current in the integrate-and-fire neuron and the Hodgkin-Huxley neuron, and at what rate does each one start firing?

## Model

The f-I curve plots firing rate (f) against injected current (I). Here it is computed for both models from earlier projects, on one figure.

| | Integrate-and-fire (Project 04) | Hodgkin-Huxley (Project 05) |
|---|---|---|
| How the rate is found | Exact formula | Simulation (Euler method, 0.01 ms step, 500 ms) |
| Current units | nA (total current into the cell) | µA/cm² (current per area of membrane) |
| Key parameters | tau = 20 ms, R = 10 MΩ, threshold 20 mV above rest | Squid axon at 6.3 °C (same parameters as Project 05) |
| Onset current | 2.0 nA (exact) | 6.3 µA/cm² (found by scanning 6.0 to 20.0 in steps of 0.1) |

Hodgkin-Huxley firing rate is taken from the average gap between spikes after 250 ms, and counted as firing only if at least 4 spikes occur after that point.

Because the two models use different current units, each curve is plotted against **input current divided by that neuron's own onset current**.

## Results

| Input (× onset) | Integrate-and-fire | Hodgkin-Huxley | Integrate-and-fire + 5 ms dead time |
|---|---|---|---|
| 1.05× | 16.4 Hz | 56.4 Hz | 15.2 Hz |
| 1.5× | 45.5 Hz | 67.2 Hz | 37.1 Hz |
| 2× | 72.1 Hz | 74.5 Hz | 53.0 Hz |
| 3× | 123.3 Hz | 85.3 Hz | 76.3 Hz |

- Hodgkin-Huxley sustained firing starts at **6.3 µA/cm²**, and jumps in at **53 Hz**.
- The integrate-and-fire neuron starts at **2.0 nA**, with the rate climbing from 0 Hz.
- The integrate-and-fire neuron overtakes Hodgkin-Huxley at about **2.1× onset**.

![f-I curves of the integrate-and-fire and Hodgkin-Huxley neurons](06-fI-curve-HHN-vs-IFN.jpg)

## Check

- The integrate-and-fire rate at 2× onset (4 nA) is 72.1 Hz, the same as the theory value in Project 04 at 4.0 nA.
- The shapes match Hodgkin's (1948) two classes of nerve firing: class 1 can fire at arbitrarily slow rates (integrate-and-fire), and class 2 starts at a minimum non-zero rate (Hodgkin-Huxley).
- The Hodgkin-Huxley onset of 6.3 µA/cm² agrees with a separate 1000 ms test, in which 6.2 µA/cm² fires 5 spikes and then stops, so sustained firing starts at 6.3.

## My twist

I added a 5 ms dead time after each spike to the integrate-and-fire neuron. Its rate at 3× onset fell from 123.3 to 76.3 Hz, because each spike now costs 5 ms of recovery, which caps the maximum rate at 200 Hz. It no longer overtakes the Hodgkin-Huxley neuron within the range tested, whose own slow recovery gates already limit its speed.

## Observations

- The Hodgkin-Huxley curve is smooth here, unlike the staircase in Project 05. Measuring the rate from the gaps between spikes avoids the 10 Hz steps of counting spikes in a 100 ms window.
- Between 1× and 3× onset, the Hodgkin-Huxley rate rises only from 53 to 85 Hz, while the integrate-and-fire rate rises from near 0 to 123 Hz.
- The integrate-and-fire curve is almost vertical just above its onset, so a tiny extra push produces a large change in rate.
- The dead time matters more the faster the neuron fires: it lowers the rate by 1.2 Hz at 1.05× onset but by 47.0 Hz at 3× onset.

## Limitations

- The two models use different current units (total current in nA against current per area in µA/cm²). Converting one to the other needs a membrane area, which the integrate-and-fire model does not have. I therefore compared them in units of each neuron's own onset current.
- The crossing at 2.1× depends on parameters I chose for the integrate-and-fire neuron (tau = 20 ms, R = 10 MΩ). It is not a property of real neurons.
- The integrate-and-fire curve is the exact formula, not a simulation (checked against simulation in Project 04). Hodgkin-Huxley is a squid axon at 6.3 °C, a single compartment, simulated with a simple Euler method.
- Whether firing counts as "sustained" depends on run length. A 200 ms run in Project 05 called 6.2 µA/cm² sustained, but longer runs show it is a short burst. The onset here is only known to within the 0.1 µA/cm² scan step.
- Only inputs up to about 3.2× onset were tested, so depolarization block is not shown.
- The 5 ms dead time was chosen by hand and not fitted to Hodgkin-Huxley.

## Files

- `fi_curve.ipynb`: the notebook
- `fi_comparison.png`: figure
