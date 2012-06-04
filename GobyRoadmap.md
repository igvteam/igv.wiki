=Roadmap for Goby support in IGV=
[Goby](http://goby.campagnelab.org") is a Java framework that strives to implement efficient and scalable storage and algorithms for NGS data. 

As of June 2 2012, the following features are implemented in IGV:
    1. Viewing Goby 2.0 Hybrid codec alignment files (IGV 2.1.17+)
    1. Alignment support to display soft-clips and their quality scores (IGV 2.1.17+)
    1. Alignment support to display all read quality scores when present in Goby alignment (IGV 2.1.17+)

Optimized performance of counts display when viewing many coverage tracks (>10) over long chromosomes. Count files include an indexed and IGV uses the index to skip to the relevant part of the histogram.

As of June 12 2011, the following features were implemented in IGV:
    1. Viewing Goby compact alignment files (Goby 1.x only in IGV 2.0)
    1. Alignment support to display paired-end information  (IGV 2.0)
    1. Alignment support to display splicing information (IGV 2.0).
    1. Goby counts archive format (committed to subversion repository, available sometimes soon as IGV early access). Goby counts store base resolution histograms in about 13 bits per transition of the histogram. This translates to about 20Mb of data for RNASeq data at the base level over a human genome, or 55Mb for a human exome (62Mb capture) with 20x coverage. 