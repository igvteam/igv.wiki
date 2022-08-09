## New coloring option _**Color alignments by > base modification (5mC)**_

This coloring scheme was designed to provide visualization of 5-Methylcytosine (5mC) modifications specified with MM/ML tags that is consistent with visualization of methylation from bisulfite sequencing.  In this scheme color for modified bases is assigned based on the probability of the modification.  Specifically:

* Base modifications with probability < 50% are colored blue

* Base modifiations with probility > 50% are colored red

* In both cases alpha transparency is applied with the degree of transparency proportional to the distance of probability from 50%.  So base modifications with probability 0% are solid blue, base modifications with probability of 100% solid red,  with increasing alpha shading applied in both cases as probability approaches 50%


### Example screenshots

Red bases indicate probability of 5-Methylcytosine (5mC) modification > 50%,  blue indicate probability of 5mC modification < 50%.
 

[[/img/5mC.png|5mC visualization]]

[[/img/5mC_zoomedin.png|5mC visualization]]

