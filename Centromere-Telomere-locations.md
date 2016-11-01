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

If you have no centromeres, set `ptel` and `cen_start` to `0`, assigning the usable seq range to `cen_end` and `qtel`.

If you have no telomere or centromere data at all you can use this to generate the file:

```
export MITO='Mito'
perl -ane 'printf qq{%s\t0\t0\t1\t%d\t.\n},$F[0],$F[1];' genome.fa.fai | grep -v $MITO > centTelo.tsv
```