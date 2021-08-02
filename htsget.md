## htsget

As of release 2.11.0 IGV supports loading BAM, CRAM, and VCF data from htsget servers.  Note BCF is not supported.  To load data from an htsget server use "File > Load from URL..."  and enter the full URL to the resource.  for Example

igv.js supports the [htsget protocol](http://samtools.github.io/hts-specs/htsget.html) for alignments in BAM format, and variants in VCF format (version 2.9).   Note CRAM and BCF formats are not currently supported for htsget.  To configure an alignment or variant track for a htsget server set sourceType to 'htsget'.

### Examples

hg38 Alignments:  https://htsget.ga4gh.org/reads/giab.NA12878.NIST7086.1

hg38 Variants: https://htsget.ga4gh.org/variants/giab.NA12878',
