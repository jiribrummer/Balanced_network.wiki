# Balanced Networks
## Jiri Brummer

### 10-6-2015
* Working on report
* Created new images of latest simulations for report

### 9-6-2015
* Working on report

### 8-6-2015
* Large simulation not finished due Windows update, unfortunately data not useful
* Working on report

### 4-6-2015
* Working on report and prepared code for large simulation, 20x20.

### 3-6-2015
* Analysing data of new synchrony measure
* Working on report

### 2-6-2015
* Discussed feedack from Fleur on first version of report
* Defined new measure for synchrony: compare the average of 3 highest peaks of global activity with the average of the three highest peaks of a poisson spike train with the same number of spikes, randomly distributed. 
* Implemented the new measure in the simulation script and prepared code for simulations during the night with new measure for synchrony.

### 1-6-2015
* Worked on new measure for synchrony

### 28 & 29-5-2015
* Worked on first version of report.

### 27-5-2015
* Analysed simulation with gext = 2-11; ginh = 1-10; stepsize 1 and timescale 500-600ms for calculations.
* Discovered an error in the k means analysis: there was no scaling performed, so clutering was driven almost only by the CV value. The influence of the synchrony measure was very little as the abosulte values are much smaller. Now used scaling, divide value by the sum of all values, and different clusters appear. 
* Added analyses results to the Notes wiki. 
* Prepared code for same simulation as yesterday, but with a intialization time of 500 ms en a record time of 700 ms in stead of initialization 500ms record 100ms, in order to hopefully get better distinction between states as there will be more data.


### 26-5-2015
* Analysed data from simulation with parameters gext 1.5-10.5, ginh 1-10, stepsize .5. Error occurred because of a memory problem. This was because every iteration the plot data was kept in working memory. Now the simulation should be able to finish.
* Edited code so only calculations are performed on the spikes between 500 and 600 ms instead of 0-600 ms. 
* Upcoming night simulations are performed with gext = 2-10; ginh = 1-10. Reason: check whether the time scale makes a difference in the quantification. 
* Made matlab script in order to determine the number of clusters. Analysed last simulation and this plot came out:

![](https://github.com/jiribrummer/Balanced_network/blob/master/results/Frequency%20analysis%20gext%201-10,%20ginh%201-10/Matlab%20edit/determination_of_clusters.png?raw=true)

If you zoom in, you can see that 4 clusters is acceptable:

![](https://github.com/jiribrummer/Balanced_network/blob/master/results/Frequency%20analysis%20gext%201-10,%20ginh%201-10/Matlab%20edit/determination_of_clusters_zoomed.png?raw=true)

### 22-5-2015
* Analysed data of synchrony measure simulations. Data output can be analysed properly in matlab. 
* For analysis see notes
* Prepared simulation for long weekend. In 1 simulation with parameters gext 1.5-10.5, ginh 1-10, stepsize .5, a 20x20 grid could be produced for both synchrony and regularity. Moreover matlab data is stored so similar analyses can be performed as on the small simulations.

### 21-5-2015
* Analysed first test of synchrony measure simulation. Worked properly, so large simulation can be run.
* Expanded script of kmeans analysis. Now a color plot is made with colors for different groups, created by the kmeans analysis. See example:
![](https://github.com/jiribrummer/Balanced_network/blob/master/results/k-means%20analyses/example%20of%20kmeans%20analysis.png?raw=true)
* Wrote script for return plot, and kmeans analysis which differentiates between different groups and colors them in the return plot. See example:
![](https://github.com/jiribrummer/Balanced_network/blob/master/results/Return%20plot/example%20of%20return%20plot,%20colored%20by%20kmeans%20analysis.png?raw=true)

### 20-5-2015
* Made histograms of scaled frequency. Besides the peak at 0, there was no second peak visible, which was expected. So as measure for synchrony, the mean of all scaled frequencies is used, without the zero's.
* Code ready for simulations of gext 1-10 & ginh 1-10.
* Made matlab script which creates colorplot of 4 clusters when CV's en frequency measures are given as input. 

### 18-5-2015
* Fixed code for smaller stepsize (0.5 in stead of 1). Now ready for simulation of 10x10 with stepsize 0.5. This wil result in a more detailed colorplot (+- 400 pixels in stead of 100).
* Meeting with Fleur about quantification of synchrony and statistics:
- Synchrony measure will be the average of the highest 10 peaks, corrected for the total frequency. So it is the relative frequency in stead of absolute, so it is better comparable between states
- Statistics: k-means will be used to differentiate between different states. Aveage values of CV and the measure for synchrony will be used.

### 13-5-2015
* Finished results section of report. (at least, the results which I already have found)

### 12-5-2015
* Finished materials & methods of report
* Created example plot voor all 4 dimensions

### 11-5-2015
* Finished introduction of report
* Working on Methods

### 8-5-2015
* Exported data from simulation to matlab and able te reproduce same color plot.
* Added code to script file so the data will automatically exported to matlab files, in order to be able to edit figures after simulations
* Analysing histograms of simulation of average CV's with ginh 1-10; gext 1-10
* Added histograms of ISI to code
* Prepare simulations for large range of parameters, with large stepsize. ginh and gext 1-50, with steps of 10, and see if the range now focussing on is the right one.

### 7-5-2015
* Working color plots of CV. Now implementing in loop for large simulations
* Color plot of CV working. Preparing code for long simulation upcoming night. Parameters using: ginh 1-10; gext 1-10.
* Code ready for large simulations. Both histograms of CV's and overall netork activity plots are saved. Finally a color plot of CV's of all parameter sets is produced.
* Worked on introduction of report.
* Added mask to prevent a colormap error when there are no spikes, ergo no CV value

### 6-5-2015
* Calculation of ISI, CV and historgram plotting working
* Now working on the color plots of the CV's of ranges of ginh and gext

### 1-5-2015
* Meeting with Fleur (see Notes wiki)
* Working on function to calculate CV and plot ISI's.

###30-4-2015
* Simulations not performed because of an error. Now fixed so next night simulations will be run.
* New range for simulations: gext: arange(1.5,6.5,.5); ginh: arange(2,6.5,.5). Hopefully gain more information about transition of different states, as the stepsize is decreased.
* Worked on framework for report. First version uploaded to github. Material to discuss on 1-5-2015 during meeting with Fleur.
* Prepared some questions to talk about on 1-5


###29-4-2015
* Analyzed results from 100 trial simulation. Notes can be found on the Notes wiki:
https://github.com/jiribrummer/Balanced_network/wiki/Notes
* Sketched an overview of interesting ranges.
* Upcoming night rerun simulations with smaller range with smaller stepsize. Hopefully gain more insight in transitions between states.
* Filled in framework for report: Introduction.

###28-4-2015
* Fixed loop for long simulations. So will be run upcoming night.
* Uploaded framework for report
* Finally got loop for large amount of simulations working. Now 100 trials can be run, png files will ne saved and vector file will still be accessible for more detailed view. So 100 png files can be scannen quite quickly and the interesting ones can be examined in more detail. 

###24-4-2015

* First feedback meeting with Fleur
* Focus on gext and ginh as parameter space and explore the different states it can reach
* Fixed external input: now a w value from a guassian distribution in stead of fixed value gext.
* gext must be >= 2 in order to maintain a balanced state. Even with ginh = 1 no balance (see img)

![](https://github.com/jiribrummer/Balanced_network/blob/master/img/Yger%202013%20network%20-%20balanced%20state%20with%201000%20neurons%20-%20ginh%20=%201%20gext%20=%201.png?raw=true)

* So other way must be tried in order to reach AI state.

* Set up loop for exploring all parameter space gext = 1-10 and ginh = 1-10. So 100 combinations will be explored. Let it run this weekend. Not working yet, saving files gives an error.



### 23-4-2015
* All parameters of Yger 2013 are implemented en simulations with large network (4500 neurons) run.
* Made independent spike trains for each neuron in stead of 1 input neuron to all neurons.
* Rerun the large network simulation.
* Because there is no input, the conductance of poisson trains is made 4 nS i.s.o. 1 nS. With this change, simulations of 4500 neuron network results in a balanced state. Not perfectly similar to Brunel but looks a bit like the AR state. 
![](https://github.com/jiribrummer/Balanced_network/blob/master/img/Yger%202013%20network%20-%20balanced%20state%20with%204500%20neurons..png?raw=true)
* What stands out is that there is quite a lot of burst firing

* First check wheter scaling factor works properly. So same parameters and 800 : 200 neurons with the previously calculated epsilon. Check whether the same results will arise.

* As shown below, after scaling the behaviour of the netwerk reamins quite the same.

![](https://github.com/jiribrummer/Balanced_network/blob/master/img/Yger%202013%20network%20-%20balanced%20state%20with%204500%20neurons%20-%20after%20scaling.png?raw=true)

* Now exploring whether other states could be reached. Trying to go from AR to SR, as the external imput parameter is the same in Brunel. So only a change in the relative strength of the inhibitory synaps should cause a state transition. Given that in the Brunel paper the ratio of g state SR:AR is 3:5 and that the AR state in the yger simulations contains a g of 8, the g in SR g should be 8/5 * 3 = 4.8. Results shown below:

![](https://github.com/jiribrummer/Balanced_network/blob/master/img/Yger%202013%20network%20-%20balanced%20state%20with%201000%20neurons%20-%20ginh%20=%204.8.png?raw=true)

* Exploring with an even lower ginh: 3. This is the ratio used in Brunel. Meanwhile trying to visualize the behaviour of both excitatory and inhibitory neurons. With ging = 3 the state reached looks quite similar to state SR of Brunel (see below). Parameters used (ginh = 3; gext = 4)

![](https://github.com/jiribrummer/Balanced_network/blob/master/img/Yger%202013%20network%20-%20balanced%20state%20with%201000%20neurons%20-%20ginh%20=%203.png?raw=true)

Now looking for the SI state. Tried several parameter sets, but not yet systematically.

-- ginh = 6; gext = 8 -- Not really a state of Brunel 9see below)

![](https://github.com/jiribrummer/Balanced_network/blob/master/img/Yger%202013%20network%20-%20balanced%20state%20with%201000%20neurons%20-%20ginh%20=%206%20gext%20=%208.png?raw=true)

next:
Possibly start from SR state is best, and from there try to find the point where it changes state.

### 22-4-2015
* Decided to let go off the convallis learning rule
* Now focussing on the network parameters of Yger 2013 and try to get it balanced. It is a neuron model which is more similar to reality. So a balanced network with this neuron is already an improvement.
* If it gets balanced, examine if all four states could be reached, and which parameter space is needed.
* Possibility: implement STDP and do unsupervised learning.

* Right now, network parameters are implemented and it is working. But no balance yet. Scaling factor of Golomb (2000) for test phase (same as in balanced network similar to Brunel).

### 21-4-2015
* Worked on synapses and learning rule
* Worked on scatter plot as Fig 2B of Yger 2013.

### 20-4-2015
* Preparation for presentation Lab Meeting

### 17-4-2015
* Inhibitory input implemented
* Initial wieghts of synapses implemented
* Working equations of neurongroep
* Synapses initialized. TODO: coulping of differential equations and check whether network behaves like prior belanced netwerk.

### 16-4-2015
* Worked on replica of Yger 2013 Fig 2A. Now working:
![](https://github.com/jiribrummer/Balanced_network/blob/master/img/Yger%202013%20Fig%20@a%20replica.PNG?raw=true)
* So now working artificial input for unsupervised learning.
* TODO: neuron equations, synapses and implementing the learning rule.

### 15-4-2015
* Worked on the artificial input neurons and partly reproduced FIG 2A of Yger 2013. To do: now input is lineair, and it has to be circular.
* Played with example code of STDP in order to understand it better. Still hard to fully understand how to translate the parameters, functions and constraints from the paper into python code.

### 14-4-2015
* Working on LIF neurons with parameters of Yger 2013. Not working yet. Trying to get the equations right.
* Didn't find any analyses in Yger 2013 similar to my previous proposal, so could continue down this road.
* Still have to formulate a clear research quation, but chose to experiment with the netwerk first to get a feeling of the possibilities. 
* Conclusion of day 1 with this set of parameters and assumptions: the methods section is quite difficult to read so I don't expect to have the network running and learning in a couple of days. So first target is going to be working LIF neurons with the parameters of the paper and reprodue figure 2 of yger (2013). 

### 13-4-2015
* Chose to focus on unsupervised learning and how different parameters of the network influence the performance of the network. Studied Yves (2013) in order to understand their methods.
* To be determined: how is performance defined and what range of the parameters will be examined? (it could be examined how the performance changes whithin a state (f.e. the Asynchronus irragular state) or between states). 
* Research question yet to be formulated
* Supplemental methods need to be looked at in order to exclude that this has already been examined in Yger (2013)

### 10-4-2015
* Focussed on unsupervised learning of balanced networks.
* Searched for literature and found serveral papers: Yger (2013), Le Mouel (2014) & Krieg (2014).
* Read Yger (2013) thorough.

### 9-4-2015
* Read literature in order to determine what could be examined next, with the working balanced network
* Found 3 main directions:
1. Spatial aspect of the neurons and their connections. There are several ways of networks: locally connected, mostly local and partially long distance and random.
2. Digging into the network dynamics which are calculated in Brunel. Via simulation the bifurcation points can be determined as well.
3. Usage of Balanced network for (unsupervised) learning and the influence of the network variables.

### 8-4-2015
* Created rasterplot function to see connections between all neurons.
* Calculated new sparseness in order to test balance with medium sized networks (from Golomb & hansel, 2000)
* Made balanced network work. Able to reproduce behaviour similar to Brunel (2000), all four states
* Created some plot function to monitor behaviour and one plot which is similar to the one in Brunel 2000.

### 7-4-2015
* First version of balanced network
* Tested with small and medium sized networks (Ne = 400 & Ni= 100). 
* Results compared with 4 states of brunel (2000). Not very convinicing yet.
* Bigger networks could not execute on current hardware

### 2-4-2015
* Working IF neuron model with one connection between excitatory neurens en one between inhibitory
* Visualization of V-t of the single neurons and a raster plot of all excitatory and inhibitory neurons
* To do: larger amount of connections (values of Brunel) between relative small amount of neurons in order to test balance.

### 1-4-2015
* Read Brunel (2000) and extracted the parameter values for the balanced network model;
* Took some tutorials of Brian;
* Played with example code of an inhibitory recurrent network (from Brain documentation);
* Set up code with initial values and working to get the group of LIF neurons working.