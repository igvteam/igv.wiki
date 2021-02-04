
Command	| Parameters | Description
------- | ----------- | ----------
new | |	Create a new session. Unloads all tracks except the default genome annotations.
load |  file |	Loads data or session files.  Specify a comma-delimited list of full paths or URLs. To explicitly specify a path to an index file use the optional "index=" parameter.  load foo.bam index=bar.bai
collapse | trackName | 	Collapses a given trackName. trackName is optional, however, and if it is not supplied all tracks are collapsed.
echo	| | Writes "echo" back to the response.  (Primarily for testing)
exit	| | Exit (close) the IGV application.
expand | trackName |	Expands a given trackName. trackName is optional, however, and if it is not supplied all tracks are expanded.
genome | genomeIdOrPath |	Selects a genome by id, or loads a genome (or indexed fasta) from the supplied path.
goto | locus or listOfLoci |	| Scrolls to a single locus or a space-delimited list of loci. If a list is provided, these loci will be displayed in a split screen view.  Use any syntax that is valid in the IGV search box.  
group |  option |	Alignment tracks only.   Group alignments by the specified option.  See below for valid option values.
region | chr start end	| Defines a region of interest bounded by the two loci (e.g., region chr1 100 200).
maxPanelHeight | height | 	Sets the number of vertical pixels (height) of each panel to include in image. Images created from a port command or batch script are not limited to the data visible on the screen. Stated another way, images can include the entire panel not just the portion visible in the scrollable screen area. The default value for this setting is 1000, increase it to see more data, decrease it to create smaller images.
setLogScale  
setSleepInterval|  ms |	Sets a delay (sleep) time in milliseconds.  The sleep interval is invoked between successive commands.
snapshotDirectory | path	| Sets the directory in which to write images.
snapshot | filename	| Saves a snapshot of the IGV window to an image file.  If filename is omitted, writes a PNG file with a filename generated based on the locus.  If filename is specified, the filename extension determines the image file format, which must be either .png or .svg.
sort | option locus | Sorts alignment or segmented copy number tracks.  See below for valid option values.  If supplied,  the locus option can define a single position, or a range.  If absent sorting will be perfomed based on the region in view, or the center position of the region in view, depending on the option.
squish | trackName | 	Squish a given trackName. trackName is optional, and if it is not supplied all annotation tracks are squished.
viewaspairs | trackName | 	Set the display mode for an alignment track to "View as pairs".  trackName is optional.
preference|  key value | 	Temporarily set the preference named key to the specified value. This preference only lasts until IGV is shut down.  The complete set of preference keys are listed [here](https://raw.githubusercontent.com/igvteam/igv/master/src/main/resources/org/broad/igv/prefs/preferences.tab).  This file is tab delimited with four columns.  The first column is the key, the third column is the value type.  For ```select``` value types the permitted values follow as a list delimited by the character```|```.
### Group option values

* STRAND
* SAMPLE
* READ_GROUP
* LIBRARY
* FIRST_OF_PAIR_STRAND
* TAG
* PAIR_ORIENTATION
* MATE_CHROMOSOME
* SUPPLEMENTARY
* MOVIE
* ZMW
* HAPLOTYPE
* READ_ORDER
* NONE
* BASE_AT_POS <locus>

### Sort option values

#### Segmented copy number 

* AMPLIFICATION
* DELETION

#### Alignments

* POSITION
* STRAND
* BASE 
* QUALITY
* SAMPLE
* READGROUP
* INSERSTSIZE
* FIRSTOFPAIRSTRAND
* MATECHR
* READORDER
* READNAME
