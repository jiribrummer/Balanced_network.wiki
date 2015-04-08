# Balanced Networks
## Jiri Brummer

### 1-4-2015
* Read Brunel (2000) and extracted the parameter values for the balanced network model;
* Took some tutorials of Brian;
* Played with example code of an inhibitory recurrent network (from Brain documentation);
* Set up code with initial values and working to get the group of LIF neurons working.

### 2-4-2015
* Working IF neuron model with one connection between excitatory neurens en one between inhibitory
* Visualization of V-t of the single neurons and a raster plot of all excitatory and inhibitory neurons
* To do: larger amount of connections (values of Brunel) between relative small amount of neurons in order to test balance.

### 7-4-2015
* First version of balanced network
* Tested with small and medium sized networks (Ne = 400 & Ni= 100). 
* Results compared with 4 states of brunel (2000). Not very convinicing yet.
* Bigger networks could not execute on current hardware

### 8-4-2015
* Created rasterplot function to see connections between all neurons.
* Calculated new sparseness in order to test balance with medium sized networks (from Golomb & hansel, 2000)
* Made balanced network work. Able to reproduce behaviour similar to Brunel (2000), all four states
* Created some plot function to monitor behaviour and one plot which is similar to the one in Brunel 2000.