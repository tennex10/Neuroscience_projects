<div align="center">

# 🧠 Neuroscience Projects

**One question. One number. One check against the real world.**

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![Google Colab](https://img.shields.io/badge/Run%20in-Colab-F9AB00?logo=googlecolab&logoColor=white)
![Status](https://img.shields.io/badge/Projects-5%20of%2010-2ea44f)

*An MBBS graduate stepping into the Neurosciences.*

</div>

---

## Projects

| | Project | Result |
|:--:|---|---|
| <img src="01-Nernst-Potential/01-Nernst-Potential.jpg" width="160"> | **[01 · Nernst potential](01-Nernst-Potential/)**<br>What is E_K at 5 mM outside, 140 mM inside? | **-89.1 mV**<br>matches textbook ≈ -90 mV |
| <img src="02-Goldman-Equation/02-Goldman-Equation.jpg" width="160"> | **[02 · Goldman resting potential](02-Goldman-Equation/)**<br>What is RMP when K⁺, Na⁺ and Cl⁻ all are accounted for? | **≈ -67 mV**<br>RMP stablizes under the influence of all 3 |
| <img src="03-Spike-Train-Analyser/03-Spike-Train-Analyser.jpg" width="160"> | **[03 · Spike train analyser](03-Spike-Train-Analyser/)**<br>How random is a 20 Hz neuron? | **CV 1.01, Fano 0.99**<br>matches Poisson theory |
| <img src="04-Integrate-and-Fire-Neuron/04-Integrate-and-Fire-Neuron.jpg" width="160"> | **[04 · Integrate and Fire Neuron](04-Integrate-and-Fire-Neuron/)**<br>How fast does a leaky neuron fire, and does the simulation match theory? | **31.1 Hz at 2.5 nA**<br>matches the exact formula |
| <img src="05-Hodgkin-Huxley-Neuron/05-Hodgkin-Huxley-Neuron.jpg" width="160"> | **[05 · Hodgkin-Huxley neuron](05-Hodgkin-Huxley-Neuron/)**<br>How does a neuron fire when built from ion channels? | **Onset 6.2 µA/cm², 70 Hz at 10**<br>spike peaks near +40 mV |
| <img src="06-fI-curve, HHH vs IFN/06-fI-curve, HHH vs IFN.jpg" width="160"> | **[06 · fI-curve, HHH vs IFN](06-fI-curve, HHH vs IFN/)**<br>How do two model neurons turn input into firing rate? | **LIF starts at 0 Hz, HH jumps in at 53 Hz**<br>curves cross at about 2.1× onset |
---

## Roadmap

- [x] 01 Nernst potential
- [x] 02 Goldman resting potential
- [x] 03 Spike train analyser
- [x] 04 Integrate-and-fire neuron
- [x] 05 Hodgkin-Huxley neuron
- [x] 06 f-I curve HHH vs IFN
- [ ] 07 EEG alpha waves
- [ ] 08 STDP learning rule
- [ ] 09 Half-centre oscillator
- [ ] 10 Hopfield memory network

---

## Method

> **Ask** a question with a number as its answer → **Build** it in Python → **Check** it against a known value → **Change** one thing and explain why.

Every project folder has its own README with the question, result, check, my own twist and limitations.

**Tools:** Python · NumPy · Matplotlib · (MNE-Python for EEG, coming)

---

## About

MBBS graduate with an interest in consciousness and cognition, combining clinical understanding with computational methods.

📧 tushamertanuj@gmail.com · 🔗 [LinkedIn](https://linkedin.com/in/tanuj-tushamer)
