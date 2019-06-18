Support for the "bedpe" format was added in release 2.6

Two primary use cases:
* Interactions
* Structural variants

Format variants
* Original spec: [bedtools](https://bedtools.readthedocs.io/en/latest/content/general-usage.html) 
* [10X](https://support.10xgenomics.com/genome-exome/software/pipelines/latest/output/bedpe) - spec compliant with additional columns

Rendering
* Arcs
* Blocks


10X files are recognized by looking for the following header line
``` 
#chrom1	start1	stop1	chrom2	start2	stop2	name	qual	strand1	strand2	filters	info 
```



