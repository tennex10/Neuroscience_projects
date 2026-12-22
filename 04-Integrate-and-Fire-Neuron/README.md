• Question: How fast does a leaky integrate-and-fire neuron fire for a steady current, and does the simulation match the exact formula?  
• Result: 1.5 nA gives no spikes (settles at -55 mV), 2.0 nA is the rheobase (no spikes, settles at -50 mV), 2.5 nA gives 31.1 Hz.  
• Check: simulated rates match the analytical formula to within 0.1 Hz.  
• Twist: the tau sentence above.  
• Limitations: the spike is a threshold-and-reset rule, not an ion-channel process. For a constant input it fires perfectly regularly (CV = 0), unlike real neurons.
