The viral sequence reference should be downloaded from NCBI and decompressed:

````
curl -sSL ftp://ftp.ncbi.nlm.nih.gov/refseq/release/viral/viral.1.1.genomic.fna.gz \
 | gunzip -c > viral.genomic.fa
curl -sSL ftp://ftp.ncbi.nlm.nih.gov/refseq/release/viral/viral.2.1.genomic.fna.gz \
 | gunzip -c >> viral.genomic.fa
````

Then convert to 2bit fasta files, see [Microbial Sequences](Microbial-sequences) for binary:

````
./faToTwoBit -noMask viral.genomic.fa 2bit/viral.genomic.merged.fa.2bit
````