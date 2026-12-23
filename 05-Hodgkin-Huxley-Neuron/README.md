# Hodgkin-Huxley Model Simulation

This repository contains a Python numerical implementation of the classic **Hodgkin-Huxley single-neuron model** (squid giant axon at \\(6.3^\circ\text{C}\\)). The simulation models membrane action potentials, gating kinetics (\\(m, h, n\\)), ionic currents, and the firing rate vs. injected current (\\(f-I\\)) response curve.

---

## 🧬 Model Overview & Mathematical Formulation

The Hodgkin-Huxley model represents the neuronal membrane as an electrical circuit. Total membrane potential \\(V\\) evolves according to:

\\[C \frac{dV}{dt} = I_{\text{ext}} - I_{\text{Na}} - I_{\text{K}} - I_{\text{L}}\\]

### Ionic Current Equations
- **Sodium Current (\\(I_{\text{Na}}\\)):** \\(I_{\text{Na}} = g_{\text{Na}} m^3 h (V - E_{\text{Na}})\\)
- **Potassium Current (\\(I_{\text{K}}\\)):** \\(I_{\text{K}} = g_{\text{K}} n^4 (V - E_{\text{K}})\\)
- **Leak Current (\\(I_{\text{L}}\\)):** \\(I_{\text{L}} = g_{\text{L}} (V - E_{\text{L}})\\)

### Gating Variable Kinetics
The open fractions for activation gating (\\(m, n\\)) and inactivation gating (\\(h\\)) follow first-order differential equations:

\\[\frac{dx}{dt} = \alpha_x(V)(1 - x) - \beta_x(V)x, \quad x \in \{m, h, n\}\\]

The rate functions \\(\alpha(V)\\) and \\(\beta(V)\\) (in \\(\text{ms}^{-1}\\)) as functions of voltage \\(V\\) (in \\(\text{mV}\\)) are:

```python
# Potassium activation (n)
a_n(V) = 0.01 * (V + 55) / (1 - exp(-(V + 55) / 10))
b_n(V) = 0.125 * exp(-(V + 65) / 80)

# Sodium activation (m)
a_m(V) = 0.1 * (V + 40) / (1 - exp(-(V + 40) / 10))
b_m(V) = 4.0 * exp(-(V + 65) / 18)

# Sodium inactivation (h)
a_h(V) = 0.07 * exp(-(V + 65) / 20)
b_h(V) = 1.0 / (1 + exp(-(V + 35) / 10))
