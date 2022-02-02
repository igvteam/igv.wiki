This page describes integration of IGV desktop with the IGV-JBrowse Circular View application, a wrapper around the JBrowse circular view component, for exploring structural variants and other long-distance interactions.  The view works with VCFs encoding structural variants,  bedPE and "interact" tracks, and paired end and split-read alignments.

## Quick Start

1. Download and install the IGV JBrowse CircularView app for your platform 

    * MacOS [IGV JBrowse CircularView-0.1.0.dmg](https://igv.org/downloads/circview/IGV%20JBrowse%20CircularView-0.1.0.dmg)
    * Windows [IGV JBrowse CircularView Setup 0.1.0.exe](https://igv.org/downloads/circview/IGV%20JBrowse%20CircularView%20Setup%200.1.0.exe)
    * Linux 
        * [IGV JBrowse CircularView-0.1.0.AppImage](https://igv.org/downloads/circview/IGV%20JBrowse%20CircularView-0.1.0.AppImage)    _Note: mustchmod+x after downloading_.
        * [igv-jbrowse-circularview-0.1.0.x86_64.rpm](https://igv.org/downloads/circview/igv-jbrowse-circularview-0.1.0.x86_64.rpm)
        * [igv-jbrowse-circularview_0.1.0_amd64.deb](https://igv.org/downloads/circview/igv-jbrowse-circularview_0.1.0_amd64.deb)

2. Start IGV, open preferences ("View > Preferences > Advanced tab), and check "Enable circview"

3. Load one of the supported file types (see below).  Features can be added to the circular view from the track menus

    * Variant tracks (VCF):  

        *  **Add SVs to Circular View**  - adds chords to the circular view for all variants in view that have info fields "CHR2" and "END". These fields are commonly added by Structural Variant callers.

    * Interact tracks (BEDPE and INTERACT): 

        * **Add features to Circular View** -  Add chords to the circular view for all features in view.

    * Alignment tracks (BAM and CRAM) 

        * **Add discordant pairs to Circular View** - Add chords representing pairs separated by > 10 KB, or on separate chromosomes.

        * **Add split reads to Circular View** - Add chords representing split reads.

4. Clicking on chords in the circular view displays both ends of chords in IGV split screen mode.

## Examples

### SKBR3 cell line

Data courtesy of the [Schatz Lab](http://schatz-lab.org/publications/SKBR3/).      _**Complex rearrangements and oncogene amplifications revealed by long-read DNA and RNA sequencing of the SKBR3 breast cancer cell line**_, Nattestad et al. (2017) [Genome Research doi: 10.1101/gr.231100.117](https://genome.cshlp.org/content/28/8/1126).

#### PacBio long read analysis

1. Start IGV

1. Start Circular View app

1. Verify the Circular View is enabled in View > Preferences > Advanced tab.

1. Load the following session from the menu item **File > Load from URL**.  Note this is an unusually large and deep coverage long read file and initial loading can take up to 20 seconds.

```
https://raw.githubusercontent.com/igvteam/igv/master/test/sessions/circview/schatz_skbr3_longreads.xml
```

5. Right click over the "Sniffles variants" track and select "Add SVs to Circular View"

5. Click "Clear All" from the Circular View app

5. From IGV jump to gene "NEMF". (type NEMF in the IGV locus / search box and click "Go").

1. Right click over alignments and select "Add Split Reads to Circular View".  You should now see arcs representing split reads from the region of NEMF in the circular view.

1. Click on one of the arcs to chromosome 17 to see both regions in IGV.

1. Right click over the reads for the rightmost panel (chr 17 region) and select "Add Split Reads to Circular View"


#### Illumina analysis

1. Start IGV

1. Start Circular View app

1. Verify the Circular View is enabled in View > Preferences > Advanced tab.

1. Load the following session from the menu item **File > Load from URL**.  Note this is an unusually large and deep coverage long read file and initial loading can take up to 20 seconds.

```
https://raw.githubusercontent.com/igvteam/igv/master/test/sessions/circview/schatz_paired-end.xml
```

5. Jump to gene "NEMF". (type NEMF in the locus / search box and click "Go").

1. Right click over the "Delly SVs" track and select "Add SVs to Circular View".

1. Click on the arcs to chromosome 17 to see both regions in IGV.

1. Right click over the reads for the rightmost panel (chr 17 region) and select "Add Discordant Pairs to Circular View"

### Chromatin Interactions

Data courtesy of [The Wei Lab](https://www.jax.org/research-and-faculty/research-labs/the-wei-lab)

Reference:  Oncogenic extrachromosomal DNA functions as mobile enhancers to globally amplify chromosomal transcription. Zhu et al (2021) [Cancer Cell DOI: 10.1016/j.ccell.2021.03.006](https://doi.org/10.1016/j.ccell.2021.03.006)

