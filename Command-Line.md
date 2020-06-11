
```
igv files locus options


-o --preferences
-b --batch
-p --port
-g --genome
-d --dataServerURL
-u --genomeServerURL
-i --indexFile
-c --coverageFile
-n --name
-l --locus
-H
--igvDirectory
--forceVersion
--version
--help
```

Example -- supply an oAuth token for a Google hosted file
```
./igv.sh  -H "Authorization: Bearer <token>" gs://genomics-public-data/platinum-genomes/bam/NA12877_S1.bam
```
