Please use the UCSC table browser to retrieve the Top 0.01 frequency Hi Seq Depth dataset:

[[https://github.com/cancerit/BRASS/wiki/images/ucscHiDepth.png|alt=ucscHiDepth_Tracks]]

Use bedTools to merge all regions within 1kb, then exclude those overlapping with coding exons.

If the extreme depth track is unavailable it can be generated using the detectExtremeDepth utility from [cgpBigWig](https://github.com/cancerit/cgpBigWig).  Please read [the relavant page from the PCAP-core documentation](https://github.com/cancerit/PCAP-core/wiki/Hi-seq-depth-regions) for more detailed instructions.