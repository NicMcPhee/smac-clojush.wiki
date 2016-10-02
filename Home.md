Welcome to the smac-clojush research repository. This repository will be used in the investigation of SMAC optimization of parameters passed into the Push-GP system Clojush. Below is an outline of current plans followed by points of possible future interest. For more information on the tools and setups being used refer to the repo's README.

##Current Plans

### Background
After successfully optimizing the RSWN problem, the parameters found were tested on four other problems, String Lengths Backwards, Syllables, Crosswords and Double Letters. 100 runs of each problem, including RSWN, were done to test the parameter effects from RSWN optimization. RSWN succeeded 95 times out of 100 which is comparable to the 98% success rate SMAC found. On the other problems the success rates were either similar to what they had been using default parameters, or in one case (crosswords?) was lower than the default success rate.

###Goal
Analyze specific SMAC parameterization for 5 problems and look for possible relationships between the parameters and their effects on the set of problems or subsets of the problems.

### Course of Action
With this knowledge we decided to setup SMAC runs to optimize all 5 of these problems individually. In order to get a better baseline we will be rerunning SMAC on RSWN to prevent difference based on machinery used. Once we have the results of the 5 problem parameter optimizations we will be able to explore the problem space more. With these parameters we will be able to try 100 run setups with the 5 different parameter sets. The hope is that this will give us more information as to possible relationships between parameters and different problem types. With this knowledge we are interested in using SMAC o optimize across multiple problem spaces, informed by the individual results.


##Future Exploration

A list of possible questions worth exploring in further SMAC related investigations.
* If our results prove fruitful use SMAC to optimize for failure. This would let us see if there are parameters that are detrimental and it would be interesting to know if these parameters would be the reverse of the parameters optimized for success i.e. would a low mutation rate that helps a problem succeed correlate to a high mutation rate being key in its failure.  (Is this worth thinking about? I can't decide if this would be interesting at all.)
* Implement genetic operators that have been brought up in previous Clojush run analysis as being possibly viable. This would allow us to test genetic operator efficacy with SMAC to find out whether or not an operator is useful or situationally useful in specific problems.
* Analyze the runs of problems with default parameters using a graph database and then compare and contrast these findings on the same process with SMAC optimized parameter runs.
* Look at the resulting programs of run winners with default parameters and SMAC parameters. It would be interesting to see if tuned parameters leads to different program structures or leads to a change in solution variability.
* Use SMAC to find parameters for a problem that has failed to find a successful individual. (Does Helmuth's dissertation have any problems that never found a success?)
* There is a mess of things that could be optimized for rather than just success. For example you could optimize for runtime or a combination of things such as success and number of generations. While interesting, at some point this has the potential to become a very deep haystack.


There is a lot of potential in the use of SMAC combined with our prior work in visualizing GP runs to uncover relationships that may be hard to suss out otherwise. Time to get to work!
