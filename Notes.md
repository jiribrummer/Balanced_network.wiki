## Notes on simultion of night 26-5 to 27-5. Calculated frequency measure for parameters ginh 1-10; gext 2-11, timescale 500-600ms. Produced color plot of all results, and per parameter set a histogram of the distribution of the relative frequencies. 

Examined is whether it makes difference to give the network some time to get alanced, and only take data of the last 100ms for measures of regularity and synchrony.

### Regularity

![](https://github.com/jiribrummer/Balanced_network/blob/master/results/Synchrony%20and%20regularity%20gext%202-11;%20ginh%201-10;%20stepsize%201;%20timescale%20500-600%20ms/Matlab%20edit/Regularity.png?raw=true)

The regularity plot is quite similar.

### Synchrony

![](https://github.com/jiribrummer/Balanced_network/blob/master/results/Synchrony%20and%20regularity%20gext%202-11;%20ginh%201-10;%20stepsize%201;%20timescale%20500-600%20ms/Matlab%20edit/Synchrony.png?raw=true)

The synchrony colorplot does not show much difference as well.

### Both Regularity and synchrony

![](https://github.com/jiribrummer/Balanced_network/blob/master/results/Synchrony%20and%20regularity%20gext%202-11;%20ginh%201-10;%20stepsize%201;%20timescale%20500-600%20ms/Matlab%20edit/Regularity%20and%20synchrony.png?raw=true)

Same goes for the 4D plot.

### Kmeans analyses

Now we can objectively see whether there appear different ranges of states:

![](https://github.com/jiribrummer/Balanced_network/blob/master/results/Synchrony%20and%20regularity%20gext%202-11;%20ginh%201-10;%20stepsize%201;%20timescale%20500-600%20ms/Matlab%20edit/Determination%20of%20number%20of%20clusters.png?raw=true)

So kmeans analyses with four clusters:

![](https://github.com/jiribrummer/Balanced_network/blob/master/results/Synchrony%20and%20regularity%20gext%202-11;%20ginh%201-10;%20stepsize%201;%20timescale%20500-600%20ms/Matlab%20edit/clusters.png?raw=true)

The  color plot shows some differences with the analysis of time scale 0-600 ms

## [EDIT. Bug discovered in kmeans. So those analyses were performed again] Notes on simultion of night 21-5 to 22-5. Calculated frequency measure for parameters ginh 1-10; gext 1-10. Produced color plot of all results, and per parameter set a histogram of the distribution of the relative frequencies.

Used elbow method to determine number of clusters:

![](https://github.com/jiribrummer/Balanced_network/blob/master/results/Frequency%20analysis%20gext%201-10,%20ginh%201-10/Matlab%20edit/determination_of_clusters_after_scaling_zoomed.png?raw=true)

kmeans analyses with 4 clusters resulted in the following clusters:

![](https://github.com/jiribrummer/Balanced_network/blob/master/results/Frequency%20analysis%20gext%201-10,%20ginh%201-10/Matlab%20edit/clustering_after_scaling.png?raw=true)

## Notes on simultion of night 21-5 to 22-5. Calculated frequency measure for parameters ginh 1-10; gext 1-10. Produced color plot of all results, and per parameter set a histogram of the distribution of the relative frequencies. 

### Color plot for all parameters

![](https://github.com/jiribrummer/Balanced_network/blob/master/results/Frequency%20analysis%20gext%201-10,%20ginh%201-10/Matlab%20edit/Colorplot%20ginh%201-10%20gext%201-10.png?raw=true)

gext = 1 row is not a balanced state, so the measure is not meaningful and therefore disturbs the color plot. Leaving out the first row, gives the following color plot:

![](https://github.com/jiribrummer/Balanced_network/blob/master/results/Frequency%20analysis%20gext%201-10,%20ginh%201-10/Matlab%20edit/Colorplot%20ginh%201-10%20gext%202-10.png?raw=true)

Tere is a difference in synchrony shown. If this is combined with the regularity data, a 4D surface plot can be made:

![](https://github.com/jiribrummer/Balanced_network/blob/master/results/Frequency%20analysis%20gext%201-10,%20ginh%201-10/Matlab%20edit/Surface%20plot%20with%20both%20regularity%20and%20synchrony.png?raw=true)

Judged by eye, you could say there is a SR state (ginh 1-3 and gext 2-10), a SI state (ginh 4-9 and gext 2-3) and a AI state (ginh 4-9 and gext 3-9). Ginh 3-4 and gext 4-9 is a kind of quite regular asynchronous state). To verify this, kmeans analysis can be performed in order to check whether these boundries are found as well. 

The kmeans analysis exposes 4 different states, but not exactly as mentioned above:

![](https://github.com/jiribrummer/Balanced_network/blob/master/results/Frequency%20analysis%20gext%201-10,%20ginh%201-10/Matlab%20edit/kmeans_of_cv_and_synchr.png?raw=true)

## Notes on simulation of night 7-5 to 8-5. Calculated average coefficient of variance for the parameters ginh 1-10; gext 1-10. Produced color plot of all results, and per parameter set a histogram of the distribution of CV's per neuron.

### Color plot of all parameters 

![](https://github.com/jiribrummer/Balanced_network/blob/master/results/colorplot,%20hist%20and%20fig%20of%20CV%20ginh%201-10,%20gext%201-10/colorplot.png?raw=true)

* The row of gext=1 is not interesting for this plot. The differences of the colors are based on a very little number of spikes. So not reliable at all!

* The second row, gext = 2, shows that with low inhibition (ginh = 1 & 2) causes high regularity. The global activity shows a SR state, so this is not a surprise. The gext = 3 cell shows a intermediate between the high and low regular cells. In the global activity this is shown as the phase transition between the SR and (as mentioned before) the bursting synchrony state. See below for the three different phases.

![](https://github.com/jiribrummer/Balanced_network/blob/master/results/colorplot,%20hist%20and%20fig%20of%20CV%20ginh%201-10,%20gext%201-10/fig2020.png?raw=true)

![](https://github.com/jiribrummer/Balanced_network/blob/master/results/colorplot,%20hist%20and%20fig%20of%20CV%20ginh%201-10,%20gext%201-10/hist2020.png?raw=true)

SR state. Almost all neurons fire after refractory period is passed, so almost all CV's are almost 0.

![](https://github.com/jiribrummer/Balanced_network/blob/master/results/colorplot,%20hist%20and%20fig%20of%20CV%20ginh%201-10,%20gext%201-10/fig2030.png?raw=true)

Transition from SR to bursting state. Some neurons still in SR but some are already bursting. This results in the following distribution of CV's:

![](https://github.com/jiribrummer/Balanced_network/blob/master/results/colorplot,%20hist%20and%20fig%20of%20CV%20ginh%201-10,%20gext%201-10/hist2030.png?raw=true)

Most neurons still van a CV value close to 1, but a significantly amount of other show more irregular behaviour as is visible in the higer mean CV value (around .5)

![](https://github.com/jiribrummer/Balanced_network/blob/master/results/colorplot,%20hist%20and%20fig%20of%20CV%20ginh%201-10,%20gext%201-10/fig2040.png?raw=true)

![](https://github.com/jiribrummer/Balanced_network/blob/master/results/colorplot,%20hist%20and%20fig%20of%20CV%20ginh%201-10,%20gext%201-10/hist2040.png?raw=true)

The synchronized regular state shows an high CV value, which would say it fires highly irregular. However, when looking at the global network activity, it looks like there is some regularity visible. Actually there are two regularities: the spikes within a burst and the bursts. Because of the 2 regularities, the overall regularity is averaged out. So an analysis of the ISI of this parameter set gives more insight (https://github.com/jiribrummer/Balanced_network/tree/master/results/colorplot%2C%20hist%20and%20fig%20of%20CV%20ginh%201-10%2C%20gext%201-10/ISI%20simulation%20gext%202)

The global activity plot and CV histogram look quite similar. But the distribution of ISI (all ISI of all neurons are added to a list and then plotted) shows 2 peaks: 1 for the regularity within a burst and 1 for between bursts. 

![](https://github.com/jiribrummer/Balanced_network/blob/master/results/colorplot,%20hist%20and%20fig%20of%20CV%20ginh%201-10,%20gext%201-10/ISI%20simulation%20gext%202/hist_ISI_2040.png?raw=true)
![](https://github.com/jiribrummer/Balanced_network/blob/master/results/colorplot,%20hist%20and%20fig%20of%20CV%20ginh%201-10,%20gext%201-10/ISI%20simulation%20gext%202/hist2_ISI_2040.png?raw=true)

Based on these observations it is questionable if the CV value is a valid measure for regularity. But for now I will continue with the analyses of the CV matrix, but this is defenately **a major point for the discussion.**

ginh increasing to 9, the global activity shows a decrease of synchronized bursting. So, from ginh = 4 untill ginh = 9, the CV value decreases, as the 'second ISI peak', the peak of the bursting behaviour, disappears. The ISI histogram becomes more and more right skewed:

![](https://github.com/jiribrummer/Balanced_network/blob/master/results/colorplot,%20hist%20and%20fig%20of%20CV%20ginh%201-10,%20gext%201-10/ISI%20simulation%20gext%202/hist_ISI_2090.png?raw=true)

Looking at the CV histograms; after the gext = 2 ginh = 4 (a highly synchronized bursting behaviour), when the ginh increases, this behaviour declines and the CV histograms become more evenly distributed, and the peak around 0 increases. This could have 2 causes: more neurons become highly regular, or the absolute number of spikes is so low (high inhibition) that when a neuron fires only 2 spikes, the CV will be zero.

![](https://github.com/jiribrummer/Balanced_network/blob/master/results/colorplot,%20hist%20and%20fig%20of%20CV%20ginh%201-10,%20gext%201-10/ISI%20simulation%20gext%202/hist2050.png?raw=true)
![](https://github.com/jiribrummer/Balanced_network/blob/master/results/colorplot,%20hist%20and%20fig%20of%20CV%20ginh%201-10,%20gext%201-10/ISI%20simulation%20gext%202/hist2090.png?raw=true)

So the conclusion of the row of gext = 2: With little inhibition the neurons are highly regular, as the refractory period is the only limit on a spike. When inhibition increases, there is a flipping point where the SR state becomes a synchronous bursting state. This flipping point is medium regular: it is a mix of neurons which fire regular and neurons which fire irregular. When the network reaches the synchronous bursting state, the CV values are very high. This is probably because of the 2 peaks in the ISI distribution. Even though the neurons fire regular within a burst, the overall regularity measure says the neurons fire irregularly. When inhibition increases more, the bursting behaviour declines and the network comes in a 'normal' irregular state, with still relatively high CV values, but based on a right skewed distribution of the ISI in stead of a distribution with 2 peaks. 

NB. As this is the lowest gext value which show balanced network activity, an extra simulation with ginh 10-14 is performed in order to see whether more inhibition changes the behaviour. The produced plots support the conclusion drawn above. Plots can be found in results folder.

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