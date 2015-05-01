## Points discussed with Fleur on 1-5
* Framework for report. Add in introduction different view op Shadlen & Newsome and Softky & Koch. 
* Calculate CV for quantification of regularity. For synchrony: make histograms of frequency and f.e. mean of 10 highest peaks as measure for synchrony.
* Possibility; make histograms of frequency and see whether these peaks differ
* Create color plots per variable to see if there are different states visible.
* Statistics to differentiate between different states: Least squares/ k-means
* With large simulations: store all data so in can be exported to matlab to try different statistics.

## Points to discuss during feedback meeting 24-4
* Submission first version report
* Final presentation in lab meeting

## Notes on results of simulation of 100 trails with various gext and ginh
### All results can be found at https://github.com/jiribrummer/Balanced_network/tree/master/results/100%20trials%2C%20ginh%20gext%20space

1. 

![](https://github.com/jiribrummer/Balanced_network/blob/master/results/100%20trials,%20ginh%20gext%20space/Edited/gext%202,%20ginh%202,%20500-600%20ms.%20Note%201.png?raw=true)

What is interesting to examine further is the difference between excitatory and inhibitory neurons. It looks like the inhibitory is more synchronized. This might be because of the sample. Separate global activity of excitatory and inhibitory neurons could show this possible difference.

Further examination did not show this:

![](https://github.com/jiribrummer/Balanced_network/blob/master/results/100%20trials,%20ginh%20gext%20space/Edited/gext%202,%20ginh%202,%20580-600%20ms,%20seperated%20global%20activity.%20Note%201.png?raw=true)

2. 

gext = 2. Low inihibition causes SR state. When inhibition increases the arises a bursting synchrony state, decending in frequency when inhibition increases. One remarkable point: ginh = 10 looks more synchronous than ginh = 9.

![](https://github.com/jiribrummer/Balanced_network/blob/master/results/100%20trials,%20ginh%20gext%20space/raw/fig29.png?raw=true)
![](https://github.com/jiribrummer/Balanced_network/blob/master/results/100%20trials,%20ginh%20gext%20space/raw/fig210.png?raw=true)

Further analyses on ginh = 11 - 15 show a pattern pretty similar to the Asynchronised irregular state of Brunel. 

![](https://github.com/jiribrummer/Balanced_network/blob/master/results/100%20trials,%20ginh%20gext%20space/raw/fig211.png?raw=true)

Now performing same simulation but with a larger population of neuron (4500):

![](https://github.com/jiribrummer/Balanced_network/blob/master/results/100%20trials,%20ginh%20gext%20space/Edited/gext%202,%20ginh%2011,%204500%20neurons.png?raw=true)

No improved result.

3. 

An overview of the parameter space. Only judged by naked eye, no quantification yet. Interesting range highlighted.

![](https://github.com/jiribrummer/Balanced_network/blob/master/results/100%20trials,%20ginh%20gext%20space/Overview%20sketch%20interesting%20range.jpg?raw=true)