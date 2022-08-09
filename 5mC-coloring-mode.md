## New coloring option "Color alignments by > base modification (5mC)"

This coloring scheme is designed to create visualizations of alignments with modified bases specified with MM and ML 
tags (see the [Sam Tags specification](https://samtools.github.io/hts-specs/SAMtags.pdf)) that are consistent with 
the color scheme for bisulfite sequencing experiments.  While designed for visualization of 5-Methylcytosine 
modifications (5mC) consistent with prior visualizations of methylation data,  it can be used to visualize any 
modification.  In this scheme color for modified bases is assigned based on the probability of the modification.  Specifically:

* Base modifications with probability < 50% are colored blue

* Base modifiations with probility > 50% are colored red

* In both cases alpha transparency is applied with the degree of transparency proportional to the distance of probability from 50%.  So base modifications with probability 0% are solid blue, base modifications with probability of 100% solid red,  with increasing alpha shading applied in both cases as probability approaches 50%


### Example screenshots

Red bases represent bases with probability of 5mC (5-Methylcytosine) modification > 50%,  blue bases with probability of 5mC modification < 50%.


[[/img/5mc.png|5mC visualization]]

[[/img/5mc_zoomedin.png|5mC visualization]]

