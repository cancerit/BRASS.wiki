Please use the provided script: `perl/bin/utils/generateGcBins.pl`

````
USAGE: generateGcBins.pl genome.fa > gcBins.bed
````

(The script is not installed to `bin` as it is only used in setup.)

Once you have generated the file, remove any contigs not found in the [centTel.tsv](../Centromere-Telomere-locations).

Once this is done `bgzip` compress and index with `tabix`.