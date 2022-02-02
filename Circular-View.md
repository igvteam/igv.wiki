This page describes integration of IGV desktop with the IGV-JBrowse Circular View application, a wrapper around the JBrowse circular view component, for exploring structural variants and other long-distance interactions.  The view works with VCFs encoding structural variants,  bedPE and "interact" tracks, and paired end and split-read alignments.

## Quick Start

1. Download and install the IGV JBrowse CircularView app for your platform 

    * MacOS [IGV JBrowse CircularView-0.1.0.dmg](https://igv.org/downloads/circview/IGV%20JBrowse%20CircularView-0.1.0.dmg)
    * Windows [IGV JBrowse CircularView Setup 0.1.0.exe](https://igv.org/downloads/circview/IGV%20JBrowse%20CircularView%20Setup%200.1.0.exe)
    * Linux [IGV JBrowse CircularView-0.1.0.AppImage](https://igv.org/downloads/circview/IGV%20JBrowse%20CircularView-0.1.0.AppImage)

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

SKBR3 cell line

Data courtesy of the [Schatz Lab](http://schatz-lab.org/publications/SKBR3/).      _**Complex rearrangements and oncogene amplifications revealed by long-read DNA and RNA sequencing of the SKBR3 breast cancer cell line**_, Nattestad et al. (2017) [Genome Research doi: 10.1101/gr.231100.117](https://genome.cshlp.org/content/28/8/1126).

PacBio long read analysis

Load the following session from the menu item **File > Load from URL**,  or [click to load](http://localhost:60151/load?file=https://raw.githubusercontent.com/igvteam/igv/master/test/sessions/circview/schatz_skbr3_longreads.xml)

```
https://raw.githubusercontent.com/igvteam/igv/master/test/sessions/circview/schatz_skbr3_longreads.xml
```


