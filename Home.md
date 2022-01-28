This area contains various guides to help you set up reference files for the overall processing script `brass.pl`.

BRASS is only suitable for Whole genome sequencing experiments. 

* [Generating brass filter file](Generating-brass-filter-file) `-filter|f`
* [Regions of excessive depth](Regions-of-excessive-sequencing-depth) `-depth|d`
* [Genome Cache File](Genome-Cache-File) `-g_cache|gc`
* [Viral Sequences](Viral-sequences) `-viral|vi`
* [Microbial Sequences](Microbial-sequences) `-microbe|mi`
* [Centromere Telomere locations](Centromere-Telomere-locations) `-centtel|ct`
* [Generate GC bins](Generate-GC-bins) `-gcbins|b`
* [Getting cytoband file](Cytoband) `-cytoband|cb`

## Primary outputs

| File                           | Description                                                                              |
|--------------------------------|------------------------------------------------------------------------------------------|
| `*.mt.brass.brm.bam`           | Mutant sample aberrantly paired reads excluding high depth regions and skipped contigs   |
| `*.wt.brass.brm.bam`           | Wildtype sample aberrantly paired reads excluding high depth regions and skipped contigs |
| `*.brass.annot.bedpe.gz`       | Final output in bedpe format                                                             |
| `*.brass.annot.vcf.gz`         | Final output in vcf format                                                               |
| `*.brass.ngscn.abs_cn.bw`      | BigWig absolute copynumber                                                               |
| `*.brass.intermediates.tar.gz` | Intermediate files                                                                       |

* [BEDPE](BEDPE)
* BEDPE - [Fusion flag](Fusion-flag)
* [Intermediates and Filtering](intermediates-and-filtering)

Reference with: [Landscape of somatic mutations in 560 breast cancer whole genome sequences. Nik-Zainal S, et al.](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4910866/#S10title)