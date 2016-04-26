`BRASS` needs to know where the centromere and telomere regions start and end.

This data is accessible for many species from UCSC:

[[https://github.com/cancerit/BRASS/wiki/images/ucscCentTelTables.png|alt=ucscCentTelTables]]

Select the relevant species and build, along with the fields indicated above.  You will need to set a filter as follows:

[[https://github.com/cancerit/BRASS/wiki/images/ucscCentTelFilter.png|alt=ucscCentTelFilter]]

Using the resulting data you construct a tab separated file following the format of this [file](https://github.com/cancerit/BRASS/blob/dev/perl/share/Rdefaults/Human.GRCh37.CentTelo.tsv):

````
chr	ptel	cen_start	cen_end	qtel	comment
1	750000	121270001	150000000	249220001	.
2	10000	89330001	95390000	242950001	.
````