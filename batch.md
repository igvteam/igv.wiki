
# Batch Commands

Parameters, if any, are order dependent.  Optional parameters are indicated by brackets ```[]```.

### ```version```

Return the IGV version.  This is only useful for _port_ commands.

### ```new```	

Create a new session.  Unloads all tracks except the default genome annotations.

genome genomeIdOrPath	Selects a genome by id, or loads a genome (or indexed fasta) from the supplied path.

### ```load file [index=file]```	

Loads data or session files.  Specify a comma-delimited list of file paths or URLs. To explicitly specify a path 
to an index file (rare) use the optional "index=" parameter, e.g   ```load foo.bam index=foo.bam.bai```

### ```goto locus```	

Scrolls to a single locus or a space-delimited list of loci. If a list is provided, these loci will be displayed in a 
split screen view.  Use any syntax that is valid in the IGV search box.  

To go to the whole genome view ```goto all```

### ```scrollToTrack [trackName]```

Scroll vertically to the specified track.

### ```collapse [trackName]```

Collapses a track with ```name == trackName```.  The trackName is optional,  if it is not supplied all tracks are collapsed.

### ```expand [trackName]```

Expand a track with ```name == trackName```.  The trackName is optional, if it is not supplied all tracks are expanded.

#### ```squish [trackName]```

Squish a track with ```name == trackName```.  The trackName is optional, if it is not supplied all tracks are squished.

### ```region chr start end```

Define a region of interest  (e.g., region chr1 100 200).

### ```snapshotDirectory path```	

Sets the directory in which to write images.

### ```snapshot filename```	

Saves a snapshot of the IGV window to an image file.  If filename is omitted, writes a PNG file with a filename 
generated based on the locus.  If filename is specified, the filename extension determines the image file format, 
which must beone of .png, .jpg, or .svg.

### ```maxPanelHeight height```	

Sets the number of vertical pixels (height) of each panel to include in image. 

Images created from a port command or batch script are not limited to the data visible on the screen. 
Stated another way, images can include the entire panel not just the portion visible in the scrollable screen area. 
The default value for this setting is 1000, increase it to see more data, decrease it to create smaller images.

### ```preference key value```

Temporarily set the preference named key to the specified value. This preference only lasts until IGV is shut down.
For a list of preference keys, descriptions, and default values 
see [preferences.tab](https://raw.githubusercontent.com/igvteam/igv/master/src/main/resources/org/broad/igv/prefs/preferences.tab).

### ```zoomin```

Zoom in by a factor of 2

### ```zoomout```

Zoom out by a factor of 2

### ```setCredentials username password```

Set default username and password for resources protected by Basic Authentication

### ```clearCredentials```

Clear default username and password

### ```oauth token```

Set an oAuth token

### ```echo	```

Writes "echo" back to the response.  (Primarily for testing)

### ```exit```	

Exit the IGV application.

###  ```remove trackName```

Remove the track with the given name.

## Copy number track

### ```sort option [range]```

Sorts sample rows in a segmented copy number track based.  Recognized values for the option parameter for segmented copy 

* AMPLIFICATION 
* DELETION

If the ```range``` parameter is absent sorting will be perfomed based on the region in view.  

## Alignment track 

### ```sort option [locus]```

Sorts alignment rows based on value of ```option``` at a single base locus.  Recognized values for the option parameter are 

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

If absent sorting will be perfomed based on the the center position of the region in view.  Note that sorting sorts
the alignments intersecting the ```locus```, alignments at other positions are in arbitrary order.

### ```group option	```

Alignment tracks only.  Group alignments by one of the following options: 
* NONE  (i.e. ungroup)
* STRAND  
* SAMPLE
* READ_GROUP
* LIBRARY
* FIRST_OF_PAIR_STRAND
* PAIR_ORIENTATION
* MATE_CHROMOSOME
* SUPPLEMENTARY
* MOVIE
* ZMW
* HAPLOTYPE
* READ_ORDER
* TAG
* BASE_AT_POS <locus>

### ```viewaspairs [option] [trackName]```	

Set the paired display mode for an alignment track to "view as pairs" if option == true, or individual reads if option = false.  If trackName it is not supplied 
the option is set for all alignment tracks.
	
### ```samplingWindowSize width```

Set the alignment downsampling window width in base pairs

### ```samplingReadCount count```

Set the maximum number of reads for each sampling bucket defined by ```samlingWindowSize```. 

## Data track 

###  ```setDataRange dataRange trackName```

Set the data range for the specified track.  The 'dataRange' parameter is a comma delimited string of the form

```min, max``` or  ```min, baseline, max```

###  ```setLogScale logScale trackName```

Enable (```true```) or disable (```false```) log scaling for the specfied track.


## Sequence track

###  ```setSequenceStrand strand```

Set the strand displayed in the sequence track (+ or -)

###  ```setSequenceShowTranslation true|false```

Hide or show 3 frame translation for the sequence track.



## Java Example

Example client controlling IGV running on localhost (127.0.0.1) through the default port (60151).

```java

class TestClient {
    public static void main(String [] args) {

        Socket socket = new Socket("127.0.0.1", 60151);
        PrintWriter out = new PrintWriter(socket.getOutputStream(), true);
        BufferedReader in = new BufferedReader(new InputStreamReader(socket.getInputStream()));

        out.println("load na12788.bam,n12788.tdf");
        String response = in.readLine();
        System.out.println(response);

        out.println("genome hg18");
        response = in.readLine();
        System.out.println(response);

        out.println("goto chr1:65,827,301");
        //out.println("goto chr1:65,839,697");
        response = in.readLine();
        System.out.println(response);

        out.println("snapshotDirectory /screenshots");
        response = in.readLine();
        System.out.println(response);

        out.println("snapshot");
        response = in.readLine();
        System.out.println(response);
    }
}
```