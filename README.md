# TivaC_ADC

## General Info
- Physical world values such as temperature, humidity, pressure, etc. are analog values.
- Transducers (also called sensors) convert physical quantities into electrical signals and produce an output that is voltage or current.
- Several techniques such as successive approximation (used by Tiva C), delta sigma, flash ADC are used for the actual conversion of values.

## Tiva C ADC
- ADC precision is 12 bits/ 4096 alternatives. That is to go from 0V to Vref, there are 2**12=4096 steps
- ADC resolution is the smallest step size. 3.3V/4096=0.81mV
- Tiva C has 2 ADCs - ADC0 and ADC1
- 12 lines available
- Tiva C has an inbuilt temperature sensor that can be used with the ADC
- Maximum sample rate of 1 million samples/sec
- 4 sample sequencers
