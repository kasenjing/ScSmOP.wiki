Welcome to the ScSmOP wiki!

# What is ScSmOP?

**S**ingle-**c**ell **S**ingle-**m**olecule **m**ultiple **O**mics **P**ipeline is a general purpose pipeline, which works for processing the "one barcode one group" type of state-of-art multi-omics data.<br>Currently, ScSmOP support for data processing of
 - ChIA-Drop, scRNA-seq, scATAC-seq, scARC-seq (10x genomics)
 - SPRITE, scSPRITE, rdSPRITE (split-pool) data.<br>
 - DIY for your data.

## Quick start

We've prepared several pipelines for easy data process, if your experiment meet the listed experiment, you can process your data as in [Easy Process](#easy-process).

<html>
 <head>
  <meta charset="utf-8" />
  <title>SheetJS Table Export</title>
 </head>
 <body>
  <table>
   <tr>
    <td t="s" id="sjs-A1">Omics</td>
    <td t="s" id="sjs-B1">Experiment</td>
    <td t="s" id="sjs-C1">Barcode(s) length</td>
    <td t="s" id="sjs-D1">UMI length</td>
    <td t="s" id="sjs-E1" white-space: nowrap>Read structure</td>
    <td t="s" id="sjs-F1">Parameter (-t)</td>
    <td t="s" id="sjs-G1">Source</td>
   </tr>
   <tr>
    <td rowspan="3" t="s" id="sjs-A2" white-space: nowrap>scRNA-seq</td>
    <td t="s" id="sjs-B2">10× Genomics (v2) Single Cell Gene Expression</td>
    <td t="n" id="sjs-C2">16</td>
    <td t="n" id="sjs-D2">10</td>
    <td t="s" id="sjs-E2">R1: Barcode-UMI&#x000d;
     <br />R2: Transcript</td>
    <td t="s" id="sjs-F2">scrna_10x_v2</td>
    <td t="s" id="sjs-G2">https://github.com/10XGenomics/cellranger/raw/master/lib/python/cellranger/barcodes/737K-august-2016.txt</td>
   </tr>
   <tr>
    <td t="s" id="sjs-B3">10× Genomics (v3) Single Cell Gene Expression</td>
    <td t="n" id="sjs-C3">16</td>
    <td t="n" id="sjs-D3">12</td>
    <td t="s" id="sjs-E3">R1: Barcode-UMI&#x000d;
     <br />R2: Transcript</td>
    <td t="s" id="sjs-F3">scrna_10x_v3</td>
    <td t="s" id="sjs-G3">https://github.com/10XGenomics/cellranger/raw/master/lib/python/cellranger/barcodes/3M-february-2018.txt.gz</td>
   </tr>
   <tr>
    <td t="s" id="sjs-B4">Drop-seq</td>
    <td t="n" id="sjs-C4">12</td>
    <td t="n" id="sjs-D4">8</td>
    <td t="s" id="sjs-E4" white-space: nowrap>R1: Barcode-UMI&#x000d;
     <br />R2: Transcript</td>
    <td t="s" id="sjs-F4">dropseq</td>
    <td t="z" id="sjs-G4"></td>
   </tr>
   <tr>
    <td t="s" id="sjs-A5">ChIA-Drop</td>
    <td t="s" id="sjs-B5">ChIA-Drop</td>
    <td t="n" id="sjs-C5">16</td>
    <td t="s" id="sjs-D5">N/A</td>
    <td t="s" id="sjs-E5" white-space: nowrap>R1: Barcode-DNA&#x000d;
     <br />R2: DNA</td>
    <td t="s" id="sjs-F5">chiadrop</td>
    <td t="s" id="sjs-G5">longranger-2.2.2/longranger-cs/2.2.2/tenkit/lib/python/tenkit/barcodes/4M-with-alts-february-2016.txt-</td>
   </tr>
   <tr>
    <td t="s" id="sjs-A6" white-space: nowrap>scATAC-seq</td>
    <td t="s" id="sjs-B6">10× Genomics (v2) Single Cell ATAC</td>
    <td t="n" id="sjs-C6">16</td>
    <td t="s" id="sjs-D6">N/A</td>
    <td t="s" id="sjs-E6"white-space: nowrap>R1: DNA&#x000d;
     <br />R2: Barcode&#x000d;
     <br />R3: DNA</td>
    <td t="s" id="sjs-F6">scatac_10x_v1</td>
    <td t="s" id="sjs-G6">cellranger-atac-2.1.0/lib/python/atac/barcodes/737K-cratac-v1.txt.gz</td>
   </tr>
   <tr>
    <td rowspan="3" t="s" id="sjs-A7" white-space: nowrap>SPRITE and derivates</td>
    <td t="s" id="sjs-B7">SPRITE</td>
    <td t="s" id="sjs-C7">4 kinds with 5 rounds</td>
    <td t="s" id="sjs-D7">N/A</td>
    <td t="s" id="sjs-E7" white-space: nowrap>R1: DPM-DNA&#x000d;
     <br />R2: Y-ODD-EVEN-ODD</td>
    <td t="s" id="sjs-F7">sprite</td>
    <td t="s" id="sjs-G7">GSE114242: GSE114242_human_config.txt.gz</td>
   </tr>
   <tr>
    <td t="s" id="sjs-B8">RD-SPRITE</td>
    <td t="s" id="sjs-C8">5 kinds with 5 rounds (label DNA with DPM, label RNA with RPM)</td>
    <td t="s" id="sjs-D8">N/A</td>
    <td t="s" id="sjs-E8" white-space: nowrap>R1: DNA/RNA&#x000d;
     <br />R2: Y-ODD-EVEN-ODD-DPM/RPM <br />
     (DPM: DNA, RPM: RNA)</td>
    <td t="s" id="sjs-F8">rdsprite</td>
    <td t="s" id="sjs-G8">https://github.com/GuttmanLab/sprite2.0-pipeline/blob/master/config.txt</td>
   </tr>
   <tr>
    <td t="s" id="sjs-B9">Single-cell SPRITE</td>
    <td t="s" id="sjs-C9">4 kinds with 6 rounds (label cells with first last 3 barcodes in Read 2, label complex with all six barcodes)</td>
    <td t="s" id="sjs-D9">N/A</td>
    <td t="s" id="sjs-E9" white-space: nowrap>R1: DNA&#x000d;
     <br />R2: Y-EVEN-ODD-EVEN-ODD-DPM</td>
    <td t="s" id="sjs-F9">scsprite</td>
    <td t="s" id="sjs-G9">https://github.com/caltech-bioinformatics-resource-center/Guttman_Ismagilov_Labs/blob/master/scSPRITE/misc/config_dpm6_y-stag_scSPRITE.txt</td>
   </tr>
   <tr>
    <td t="s" id="sjs-A10">scARC-seq</td>
    <td t="s" id="sjs-B10">10× Genomics Single Cell Multiome ATAC + Gene Expression</td>
    <td t="s" id="sjs-C10">Gene Expression library: 16, ATAC library: 16</td>
    <td t="s" id="sjs-D10">Gene Expression library: 12; ATAC library: N/A</td>
    <td t="s" id="sjs-E10">R1: DNA (R1 in ATAC)&#x000d;
     <br />R2: Barcode (R2 in ATAC)&#x000d;
     <br />R3: DNA (R3 in ATAC)&#x000d;
     <br />R4: Barcode-UMI (R1 in GEX)&#x000d;
     <br />R5: Transcript (R2 in GEX)</td>
    <td t="s" id="sjs-F10">scarc_10x_v1</td>
    <td t="s" id="sjs-G10">737K-arc-v1-scrna.txt:cellranger-arc-2.0.2/lib/python/cellranger/barcodes/737K-arc-v1.txt.gz; 737K-arc-v1-scatac.txt:cellranger-arc-2.0.2/lib/python/atac/barcodes/737K-arc-v1.txt.gz</td>
   </tr>
  </table>
 </body>
</html>

### Easy process

Run pipeline under directory you want to preserve the result.
```
    (ScSmOP) ~:$ ~/ScSmOP/scsmop.sh  -t chiadrop -n CHDP -1 CHDP_R1.fastq.gz -2 CHDP_R2.fastq.gz -b ~/RefGenome/bwa_dm3_ref/dm3.fa -s dm3.size.txt
```
Different experiment require different parameters:
```
    (ScSmOP) ~:$ ~/ScSmOP/scsmop.sh 

    Usage: ./scsmop.sh [options] -t [STR] -n [STR] -1 [FILE] -2 [FILE] -r [DIR]
        -t Experiment type: sprite, scsprite, rdsprite, chiadrop, scrna_10x_v3, scrna_10x_v2, dropseq, scatac_10x_v1, scarc_10x_v1.
        -n Library name.
        -1 Read 1 FASTQ.
        -2 Read 2 FASTQ.
        -3 Read 3 FASTQ.
        -4 Read 4 FASTQ.
        -5 Read 5 FASTQ.
        -r STAR reference genome directory.
        -b BWA reference genome directory.
        -c Custom configuration file.
        -w Custom whitelist.
        -@ Thread to use.
        -p Custom ScSmOP directory.
        -s Chromosome size file, need by chiadrop, scatac_10x_v1, scarc_10x_v1.

    Processing scARC-seq, specify FASTQs through -1 ATAC R1 -2 ATAC R2 -3 ATAC R3 -4 GEX R1 -5 GEX R2, others refer to the table at Github.
    Processing chiadrop, scatac_10x_v1, scarc_10x_v1 requires genome chromosome sizes file showing chromosome length, specify with -s [FILE].

    Universal pipeline for multi-omics data process: <https://github.com/ZhengmzLab/ScSmOP/wiki>.
```

**Generate configuration file for your own data** 

A more specific custome configuration can be found at [here](#type-2)

First edit the OriginalConfigFile.json corresponding to you experiment: e.g. OriginalConfigFile_ChIA-Drop.json

```
    {
        "barcode chain" : [ {"BC-GENOMEA|1": "R1:1"}, {"GENOMEA|2":"R2:1"}],
        "identifier" : [{"COMPLEX":"BC"}],
        "barcode type" : 
        {
            "GENOMEA|1":
            {
                "SPACE": 8
            },
            "BC": 
            {
                "SPACE": 0,
                "LAXITY": 0,
                "LENGTH": "16",
                "DENSE":1,
                "MISMATCH": 1,  
                "WHITE LIST":"../BarcodeBucket/4M-with-alts-february-2016.txt" # barcode whitelist file directory.
            }
        }
    }
```    

Then generate the actual configuration file used by BARP

```
    python3 ScSmOP/PythonScript/GenerateConfigFile.py -i OriginalConfigFile_ChIA-Drop.json -o NewChIA-Drop
```    

This will generate configuration file: *NewChIA-Drop_config.json*



## Output of ScSmOP

There are four directories storing the processed files by ScSmOP:

- 01.BarcodeIden
  - Results of barcode identification
    - [Result FASTQs](#resulting-fastqs) with idenfified barcodes and identifier information 
    - [Barcoding statistics](#barcoding-statistics)
    - [Genomic material statistics](#genomic-material-statistics)
    - [Library idb files](#idb-files)
- 02.ReadAlign
  - [Results of read alignment](#result-of-read-alignment)
- 03.GroupAndRefine
  - Results of barcode grouping and data refinement:
    - [Alignment filteration](#filtered-alignment)
    - [Barcode grouping](#cluster-and-rdpcluster)
    - [Removing duplication/Merging fragment](#cluster-and-rdpcluster)
    - [Further refinement](#raw_matrix)
    - [Final results](#filtered_matrix)
- 04.QualityAssess
  - Result of library statistic
    - Statistic table
    - Statistic plot if have

### File format explanation

#### Resulting FASTQs
There were three possible kinds of output FASTQs: DNA, RNA, NDNR, each kinds of FASTQs have *n* read corresponding to the input FASTQs from Read 1 to Read 4.
- DNA FASTQs: Reads sorted to DNA based on identified barcode.
- RNA FASTQs: Reads sorted to RNA based on identified barcode.
- NDNR FASTQs: Reads can not sorted to DNA or RNA based on identifed barcode.

The format of FASTQ is just like the original FASTQ format with identified barcode and identifiers store in the name each record.
```
    @SRR7216005.man.87|||DPM6D6|NYBot17_Stg|Odd2Bo30|Even2Bo22|Odd2Bo50|||COMPLEX_1
    TTTGAGGGCTGACTCTTTACTTGCACTGTCCTAGGTAGGAAGTGGAAGATAAAAAA
    +
    EEEEEEEEEEEAEEEEEEEEEEEEAEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEE
```
```
    @SRR7722051.1.1|||BC:AGTACCACAAGAAGAG|||COMPLEX_1
    ATTGGGGTATAAAATGAGAAAATTTTAAGTCGATTTACAAGTGTAAAAAAAATGTCAAAAAATATCACCTTATTTTTCGGAAGTGTGGGCGTGACAGTTTTGTGCGGCACGGAAGAGCACACGNCTG
    +
    <-7<J<AJAFAFFJJJ-A7--<-<AFJA--<FAFAFFFJ<F<AFFF<F-7F<FAJFAAFFFA<JJAJJJJFJ<F<F7FF<<-)7-7-))7)--FFJ<--A7FF-A)-))--)7-<-<F<)A77#F<7
```
```
    @SRR12212044.sra.3|||NYbotLigEven_D12_Stg|Even2Bo70|Odd2Bo1|Even2Bo75|Odd2Bo88|DPMPRE|DPM6bot91|||CELL_1|COMPLEX_1
    NTGCCAGGGGGTTGAATGTCTTTTTCCTTTTCTTACTAAGAATATAGTACTTGACAACACGCTGCCATTAGGAAGAAGAAAATAATCTTACGAGAAGAAA
    +
    #FFFFFFFF,,FFFFFFFFF::FFFFFFFFFFFF:FF:FFF::FFFFFFFFFFFFFFFFFFFFFFF,FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF
```
The name is separated to 3 fields with `|||`:
|Field|Content|Description|
|----|----|----|
|1<sup>st<sup>|Sequence name|Only retain the name before the first space appear the original FASTQ|
|2<sup>nd<sup>|Identified barcode|Barcodes are separated with `|`, each barcode can be name or "Barcode type":"Corresponding barcode in whitelist"; if no corresponding White barcode, "NOT_FOUND" is write.|
|3<sup>rd<sup>|Identifier|Identifiers are separated with `|`, each identifier is specified with "Type"_"ID", the "ID" of each identifier is independent.

#### Barcoding statistics
```
    *** $ head BarcodeIdentification_statistic.txt ***
    COMPLEX : 7132895
    [DPM] [GENOMEA|1] | Read Count : 42888991
    [Not_Found] [GENOMEA|1] | Read Count : 1528760
    [DPM] [Not_Found] | Read Count : 0
    [Not_Found] [Not_Found] | Read Count : 0
    [Y] [ODD] [EVEN] [ODD] | Read Count : 28032533
    [Y] [ODD] [Not_Found] [Not_Found] | Read Count : 7792381
    [Y] [ODD] [EVEN] [Not_Found] | Read Count : 3383577
    [Y] [Not_Found] [Not_Found] [Not_Found] | Read Count : 2404195
    [Not_Found] [ODD] [EVEN] [ODD] | Read Count : 929331
```
The first several lines specifies the unique group count in the processed library.

The next lines specifies the read count of each barcode permutation in the processed library, the read count should be modified to recover real situation according to [Barcode identification algothrim](#barcode-identification).

#### Genomic material statistics
```
    *** $ head stat ***
    Total reads:44417751
    Total DNA reads:0
    Fully barcoded DNA reads:0
    Not fully barcoded DNA reads:0
    Total RNA reads:0
    Fully barcoded RNA reads:0
    Not fully barcoded RNA reads:0
    Total non-defined reads:44417751
    Fully barcoded non-defined reads:27219050
    Not fully barcoded non-defined reads:17198701
```
Reads sorted to DNA, RNA or NDNR and fully barcoded count in each categories.
#### IDB files
Please refer to the supplementary note of the paper for detailed IDB value.
```
    *** $ head rdSPRITE.COMPLEX.idb ***
    --- IDB value - IDB ID - IDB count in the library ---
    83886080        3639261 2
    138414081       1243089 1
    25169922        134200  1
    125833218       5075147 1
```
#### Result of Read alignment
|File name|Description|Appear in|
|---|---|---|
|LIB_DNA.bam|DNA alignment|ChIA-Drop, SPRITE, rdSPRITE, scATAC-seq|
|LIB.Barcoded.Aligned.out.bam|Fully barcoded DNA alignment|scSPRITE|
|LIBAligned.sortedByCoord.out.bam|Fully barcode RNA alignment|scRNA-seq, Spatial-RNA-seq, rdSPRITE|
|LIBSignal.Unique.str1.out.bg; LIBSignal.Unique.str2.out.bg|RNA Coverage|scRNA-seq, Spatial-RNA-seq, rdSPRITE|
#### Filtered alignment
Alignments are filtered to retain uniquely mapped reads.
|File name|Filter with samtools|Description|Appear in|
|---|---|---|---|
|LIB.F2304.q30.bam| -F 2304 -q 30| Uniquely aligned DNA with valid barcode|ChIA-Drop|
|LIB.PrimaryAlign.out.bam| -F 0x100|One alignment for one read|scRNA-seq, scRNA-seq in scARC-seq|
|LIB_DNA.F2304.q30.bam| -F 2304 -q 30| Uniquely aligned DNA with valid barcode|scATAC-seq, scATAC-seq in scARC-seq|
|LIB.Barcoded.Aligned.out.bam| -q 255 | Uniquely aligned DNA with full set of barcode|scSPRITE|
|LIB.Barcoded.UniqAlign.DNA.bam|-F 2304 -q 30|Uniquely aligned DNA with full set of barcode|rdSPRITE,SPRITE|
|LIB.Barcoded.UniqAlign.RNA.bam|-q 255|Uniquely aligned RNA with full set of barcode|rdSPRITE|
|LIB_P2S.bam|-|One alignment for one read with barcode and UMI information stored in bam field: CB and UR respectively|scATAC-seq, scATAC-seq in scARC-seq|
#### cluster and RDP.cluster
```
    *** $ head rdSPRITE.DNA.cluster ***
    #This file is produced by barp p2s.
    @CN     COMPLEX Count
    COMPLEX_4196353 2   chr2    96439353    96439478    chr2    96445065    96445120
    COMPLEX_4200451 2   chr1    85968959    85969031    chr1    85968959    85969031
    COMPLEX_8196    5   chr2    157832187   157832245   chr2    157883432   157883582   chr2    157832187   157832245   chr2    157832187    157832245        chr2    157883432 157883582
    COMPLEX_4204549 1   chr8    14266475    14266539
    COMPLEX_4208647 1   chr7    27303335    27303459
```
```
    *** $ head rdSPRITE.DNA.RDP.cluster ***
    # This file is produced by barp rdp
    @CN     complex COUNT
    COMPLEX_4196353 2   chr2    96439353    96439478    chr2    96445065    96445120    1   1
    COMPLEX_4200451 1   chr1    85968959    85969031    2
    COMPLEX_8196    2   chr2    157832187   157832245   chr2    157883432   157883582   3   2
    COMPLEX_4204549 1   chr8    14266475    14266539    1
    COMPLEX_4208647 1   chr7    27303335    27303459    1
```
```
    *** $ head scSPRITE.DNA.RDP.cluster ***
    # This file is produced by barp rdp
    @CN     cell    complex COUNT
    CELL_926    COMPLEX_2049    1   chr16   38350928    38350960    2
    CELL_778    COMPLEX_4098    1   chr8    9041233     9041287     1
    CELL_1192   COMPLEX_6147    1   chr10   17566046    17566141    1
    CELL_157    COMPLEX_8196    8   chr2    98667125    98667213    chr1    3037492 3037582 chr2    98667125    98667215    chr2    98666550    98666640    chr3    7058394 7058484 chrUn_GL456383  28713   28802   chr2    98666874    98666964    chr2    98662870    98662960    1   1    7   1   1   1   1   1
```
**cluster** stores the deconvolved biological groups with *one-line-one-group* fanshion as we called [***inline BED format***](#cluster-and-rdpcluster). The format split each line as 4 fields that the field are not splited by certain symbols, instead these fields are organized based the count field. 
**RDP.cluster** stores the deduplicated groups, the duplicates times are stored in the forth field for each fragment.
|Field|Content|Description|
|---|-----|---|
|1<sup>st<sup>|Group field|This field contains columns before "Count" field, specifying the biological group of all the fragments within the line.|
|2<sup>nd<sup>|Count field|This field has only one column specifies the fragment count within the group.|
|3<sup>rd<sup>|Fragments field| Fragments within the group that each fragment is specified with chromosome start end.|
|4<sup>th<sup>|Additional field| This field stores additional information for each fragment, if there are multiple additional information for each fragment, the information should be recorded separately.|

 An example of [***inline BED format***](#cluster-and-rdpcluster) with two addition information for each fragments: InfoA and InfoB.
```
    COMPLEX_8196    2   chr2    157832187   157832245   chr2    157883432   157883582   InfoA   InfoA   InfoB   InfoB
```
#### Merged cluster
**Merged_cluster.txt** stores the information of merged fragments in ChIA-Drop with [***inline BED format***](#cluster-and-rdpcluster).
#### Qualified fragments in scATAC-seq
[**LIB.Qualified.bed**](#qualified-fragments-in-scatac-seq) converted the [***inline BED format***](#cluster-and-rdpcluster) RDP.cluster to bed format that the columns corresponding with: Fragment chromosome | start | end | Cell ID | Duplicate time. 
```
    *** $ head PBMC.Qualified.bed ***
    chr10   116264702   116264748   CELL_2049   1
    chr18   23631039    23631090    CELL_4098   2
    chr5    175075551   175075637   CELL_6147   1
```
[**LIB.Qualified.Sorted.bed**](#qualified-fragments-in-scatac-seq) sorting the fragments from **LIB.Qualified.bed** according to genomic coordinates.
```
    *** $ head PBMC.Qualified.Sorted.bed ***
    chr1    10074   10322   CELL_63 1
    chr1    10098   10334   CELL_220        1
    chr1    10152   10438   CELL_118        1
    chr1    10169   10341   CELL_185        1
    chr1    10229   10304   CELL_550        1
```
[**LIB.QualifiedFragments.bedgraph**](#qualified-fragments-in-scatac-seq) generated coverage from **LIB.Qualified.Sorted.bed** using *bedtools genomecov*.
```
    *** $ head PBMC.QualifiedFragments.bedgraph ***
    chr1    10074   10098   1
    chr1    10098   10152   2
    chr1    10152   10169   3
    chr1    10169   10229   4
    chr1    10229   10248   5
```
[**LIB.narrowPeaks**](#qualified-fragments-in-scatac-seq) called peaks from **LIB.QualifiedFragments.bedgraph** using *macs2 bdgpeakcall*.
```
    *** $ head PBMC.narrowPeaks ***
    track type=narrowPeak name="PBMC.narrowPeaks" description="PBMC.narrowPeaks" nextItemButton=on
    chr1    778240  779288  PBMC.narrowPeaks_narrowPeak1    1550    .       0       0       0       466
    chr1    817218  817486  PBMC.narrowPeaks_narrowPeak2    320     .       0       0       0       149
    chr1    826703  826928  PBMC.narrowPeaks_narrowPeak3    70      .       0       0       0       28
    chr1    827068  827852  PBMC.narrowPeaks_narrowPeak4    1240    .       0       0       0       523
```
[**LIB.PeakCellCount.bed**](#qualified-fragments-in-scatac-seq) Fragment counts fall into each called peak for each cell.
```
    *** $ head PBMC.PeakCellCount.bed ***
    -- Peak coordinate --  -- Cell ID --    -- Fragment count --
    chr1    778240  779288  CELL_187        2
    chr1    778240  779288  CELL_154        2
    chr1    778240  779288  CELL_275        2
    chr1    778240  779288  CELL_38 4
    chr1    778240  779288  CELL_341        2
```
#### SubGEM
**SubGEM** is generated for ChIA-Drop type data with [***inline BED format***](#cluster-and-rdpcluster), complexes are splited into subGEMs by chromosome. 
```
    *** $ head CHDP.ChIADrop.SubGEM ***
    --- The complex are named as "COMPLEX_ID-nth SubGEM in the complex" ---
    COMPLEX_2049-0  1   chr2    12713870    12714100
    COMPLEX_2049-1  1   chr2R   7863021     7863695
    COMPLEX_2049-2  1   chr3L   11185707    11185889
    COMPLEX_2049-3  1   chr3R   3018595     3018777
    COMPLEX_4098-0  2   chr2R   6408379     6408606     chr2R   12027465    12027974
    COMPLEX_4098-1  4   chr3L   1490949     1491382     chr3L   4460139     4460366     chr3L   21232289    21232501    chr3L   22314225    22314879
    COMPLEX_4098-2  5   chr3R   3671537     3671764     chr3R   5063085     5063312     chr3R   9839373     9839600     chr3R   19349478    19349626    chr3R   25367853    25368080
    COMPLEX_4098-3  2   chrX    9123872     9124094     chrX    17155881    17156108
```
#### rgn file
**rgn file** is generated for visualized by ChIA-View with one line one fragment, the forth line in the **.rgn** files is the unique ID of the fragment.
```
    *** $ head rdSPRITE.DNA.rgn ***
    --- For data do not require SubGEM, the complexes are named as "COMPLEX_ID-Total fragment in the complex-nth fragment" ---
    chr2    96439353        96439478        COMPLEX_4196353-2-0
    chr2    96445065        96445120        COMPLEX_4196353-2-1
    chr1    85968959        85969031        COMPLEX_4200451-1-0
    chr2    157832187       157832245       COMPLEX_8196-2-0
```
```
    $ head CHDP.rgn
    --- For data requires SubGEM, the complexes are names as "COMPLEX_ID-nth SubGEM-Total fragment in the SubGEM-nth fragment" ---
    chr2L   12713870        12714100        COMPLEX_2049-0-1-0
    chr2R   7863021 7863695 COMPLEX_2049-1-1-0
    chr3L   11185707        11185889        COMPLEX_2049-2-1-0
    chr3R   3018595 3018777 COMPLEX_2049-3-1-0
    chr2R   6408379 6408606 COMPLEX_4098-0-2-0
    chr2R   12027465        12027974        COMPLEX_4098-0-2-1
```
#### raw_matrix
There were at least three files under the directory. Showing the result for all the barcodes. The name of the directory do not necessarily named as raw_matrix, it can be raw for scRNA-seq related pipeline under Solo.out/Gene/.
|File name|Description|Experiment|
|---|---|---|
|features.tsv|Gene information as row name of expression matrix|scRNA-seq, scRNA-seq in scARC-seq|
|barcodes.tsv|Barcode information as column name of expression matrix|scRNA-seq, scRNA-seq in scARC-seq|
|matrix.mtx|Expression matrix/peak cell fragment count matrix as matrix market format|scRNA-seq, scATAC-seq, scRNA-seq in scARC-seq, scATAC-seq in scARC-seq|
|barcodes.tsv_BARPID.txt|Converted barcode sequence to BARP identifier ID|scRNA-seq in scARC-seq|
|BarcodeToBARPIDConvertTable.tsv|Pairwise conversion from barcode to BARP ID| scRNA-seq in scARC-seq|
|Peak|Peak information as row name of peak cell fragment count matrix|scATAC-seq, scATAC-seq in scARC-seq|
|Cell|Cell information as column name of peak cell fragment count matrix| scATAC-seq, scATAC-seq in scARC-seq|
|filtered_cells.tsv| Filtered barcodes with emptyDrops|scATAC-seq, scATAC-seq in scARC-seq|

```
    *** $ head features.tsv ***
    --- Gene ID - Gene symbol - Gene Expression ---
    ENSG00000223972.5       DDX11L1 Gene Expression
    ENSG00000227232.5       WASH7P  Gene Expression
    ENSG00000278267.1       MIR6859-1       Gene Expression
    ENSG00000243485.5       MIR1302-2HG     Gene Expression
    ENSG00000284332.1       MIR1302-2       Gene Expression
```
```
    *** $ head barcodes.tsv ***
    AAACAGCCAAACCTAT
    AAACAGCCAAACCTTG
    AAACAGCCAAACGGGC
    AAACAGCCAAACTAAG
    AAACAGCCAAACTGCC
```
```
    *** $ head matrix.mtx ***
    --- Header line (necessary) tells the attributes of MatrixMarket ---
    --- %%MatrixMarket - object - format - field - symmetry ---
    %%MatrixMarket matrix coordinate integer general
    --- Annotation line ---
    %
    --- row number - column number - total value ---
    58780 303576 3981045
    --- row index column index - value ---
    665 1 1
    2910 1 1
    3236 1 1
    6355 1 1
    6475 1 1
    17632 1 1
```
Detailed information about MatrixMarket([English](https://math.nist.gov/MatrixMarket/formats.html), [中文](https://zhuanlan.zhihu.com/p/147640256)).
```
    $ head barcodes.tsv_BARPID.txt
    CELL_16833
    CELL_60050
    CELL_149669
    CELL_174442
    CELL_120091
    CELL_119651
```

```
    $ head BarcodeToBARPIDConvertTable.tsv
    AAACAGCCAAACCTAT        CELL_16833
    AAACAGCCAAACCTTG        CELL_60050
    AAACAGCCAAACGGGC        CELL_149669
    AAACAGCCAAACTAAG        CELL_174442
    AAACAGCCAAACTGCC        CELL_120091
```
```
    head filtered_cells.tsv
    CELL_2585
    CELL_53
    CELL_1174
    CELL_2272
    CELL_664
```
#### filtered_matrix
There were at least three files under the directory. Showing the result filtered for real cells. The name of the directory do not necessarily named as raw_matrix, it can be raw for scRNA-seq related pipeline under Solo.out/Gene/.
|File name|Description|Experiment|
|---|---|---|
|features.tsv|Gene information as row name of expression matrix|scRNA-seq, scRNA-seq in scARC-seq|
|barcodes.tsv|Barcode information as column name of expression matrix|scRNA-seq, scRNA-seq in scARC-seq|
|matrix.mtx|Expression matrix/peak cell fragment count matrix as matrix market format|scRNA-seq, scATAC-seq, scRNA-seq in scARC-seq, scATAC-seq in scARC-seq|
|barcodes.tsv_BARPID.txt|Converted barcode sequence to BARP identifier ID|scRNA-seq in scARC-seq|
|BarcodeToBARPIDConvertTable.tsv|Pairwise conversion from barcode to BARP ID| scRNA-seq in scARC-seq|
|Peak|Peak information as row name of peak cell fragment count matrix|scATAC-seq, scATAC-seq in scARC-seq|
|Cell|Cell information as column name of peak cell fragment count matrix| scATAC-seq, scATAC-seq in scARC-seq|
|results.tsv|Pairwise cell to cell same transposition event count matrix [scATAC-seq algorithm](#scatac-seq-algorithm)| scATAC-seq, scATAC-seq in scARC-seq|

|-|CELL_10|CELL_11|CELL_524|CELL_13|CELL_39|CELL_101|CELL_105|CELL_106|CELL_108|CELL_958|
|---|---|---|---|---|---|---|---|---|---|---|
|**CELL_10**|31758|200|142|331|118|294|284|344|387|32|
|**CELL_11**|200|2540|45|93|23|77|110|98|91|6|
|**CELL_524**|142|45|2656|68|15|64|75|96|64|527|
|**CELL_13**|331|93|68|5106|65|100|177|203|191|11|
|**CELL_39**|118|23|15|65|786|41|54|50|69|3|
|**CELL_101**|294|77|64|100|41|3214|148|175|128|18|
|**CELL_105**|284|110|75|177|54|148|5204|225|148|13
|**CELL_106**|344|98|96|203|50|175|225|4784|159|24|
|**CELL_108**|387|91|64|191|69|128|148|159|6388|17|
|**CELL_958**|32|6|527|11|3|18|13|24|17|78|



## Case of study

------
We prepared 8 dataset from different types of single-cell single-molecule omics.

<!-- |scRNA-seq|10× Genomics (v3) Single Cell Gene Expression|Human PBMC 1k|https://cf.10xgenomics.com/samples/cell-exp/3.0.0/pbmc_1k_v3/pbmc_1k_v3_fastqs.tar|Taking line 1| -->
|Omics|Experiment|Dataset|Source|Notes|
|---|---|---|---|---|
|scRNA-seq|[10× Genomics (v3) Single Cell Gene Expression](#10×-genomics-v3-single-cell-gene-expression)|PBMC_5k|<http://s3-us-west-2.amazonaws.com/10x.files/samples/cell-exp/3.0.2/5k_pbmc_v3/5k_pbmc_v3_fastqs.tar>|**pallarelly processed with universc**|
|Single-molecule 3D Genomics|[ChIA-Drop](#chia-drop)|CHDP|SRR7722051||
|Single-molecule 3D Genomics|SPRITE|SPRITE|SRR7216005||
|Sinle-molecule 3D Genomics|RNA-DNA SPRITE|rdSPRITE|SRR11892191||
|Single-cell single-molecule 3D Genomics|scSPRITE|mESC scSPRITE|SRR12212044|Take out first 71,667,907 reads for processing|
|scATAC-seq|10× Genomics (v2) Single Cell ATAC|Human PBMC|<https://www.10xgenomics.com/resources/datasets/500-peripheral-blood-mononuclear-cells-pbm-cs-from-a-healthy-donor-next-gem-v-1-1-1-1-standard-2-0-0>||
|Single-cell multisome|Chromium Single Cell Multiome ATAC + Gene Expression|Human PBMC|<https://www.10xgenomics.com/resources/datasets/pbmc-from-a-healthy-donor-no-cell-sorting-3-k-1-standard-2-0-0> ||
|Spatial Transcriptomics|Visum Spatial Gene Expression|mouse olfactory bulb|<https://www.10xgenomics.com/resources/datasets/adult-mouse-olfactory-bulb-1-standard-1>||
|scRNA-seq|10× Genomics (v3) Single Cell Gene Expression|Tiny FASTQ of human chr21|<https://github.com/minoda-lab/universc/tree/master/test/shared/cellranger-tiny-fastq/3.0.0>|**pallarellyprocessed with universc**;Mapping to tiny ref genome.|
|scRNA-seq|Drop-seq|Tiny FASTQ of human chr21|<https://github.com/minoda-lab/universc/tree/master/test/shared/dropseq-test>|**pallarellyprocessed with universc**;Prepared with *prepare_files.sh*, or download from <https://github.com/kasenjing/testdatascsmop>.|
|scRNA-seq|10× Genomics (v3) Single Cell Gene Expression using Chromium Single Cell Multiome ATAC + Gene Expression kit capture 3' end RNA|Human GM12878 and Drosophila S2 cell|Lab generated|-|A case of study for DIY|

*We are offering some prepared tiny FASTQs at <https://github.com/kasenjing/testdatascsmop>. You can also test running using those data.*

<a id="sra-install"> ***Some of these data require sra-tools installed. Install sra-tools as follow or refer to <https://github.com/ncbi/sra-tools>.*** </a>

```
    # perform once to install
    (ScSmOP) :~$ wget https://ftp-trace.ncbi.nlm.nih.gov/sra/sdk/3.0.5/sratoolkit.3.0.5-ubuntu64.tar.gz
    (ScSmOP) :~$ tar -zxvf sratoolkit.3.0.5-ubuntu64.tar.gz

    # export tools to environment PATH every time run sra-tools
    (ScSmOP) :~$ export PATH=$PATH:$PWD/sratoolkit.3.0.5-ubuntu64/bin

    # or export tools to environment PATH once for all.
    (ScSmOP) :~$ echo "PATH=$PATH:$PWD/sratoolkit.3.0.5-ubuntu64/bin" >> ~/.bashrc
    (ScSmOP) :~$ source ~/.bashrc
```

-----

### 1 10× Genomics (V3) Single Cell Gene Expression

**Project description**

This library is prepared from peripheral blood mononuclear cells (PBMCs) from a human. 5k Peripheral Blood Mononuclear Cells (PBMCs) from a Healthy Donor (v3 chemistry) <https://www.10xgenomics.com/resources/datasets/5-k-peripheral-blood-mononuclear-cells-pbm-cs-from-a-healthy-donor-v-3-chemistry-3-1-standard-3-0-2>.

The reference genome we selected is ***hg38***, and library name set to ***PBMC_5k***.

**Suppose ScSmOP has been installed**
*If following elements are not available, please install by referencing ScSmOP Github Readme. <https://github.com/ZhengmzLab/ScSmOP>*

**Suppose ScSmOP pipeline has been installed @**
*<small>If downloaded ScSmOP through `wget`, the ScSmOP should be changed to ScSmOP-0.1.3 as ~/ScSmOP-0.1.3/</small>*

```
    ~/ScSmOP/
```

**Suppose STAR index has been generated @**

```
    ~/ScSmOP/RefGenome/refdata-gex-GRCh38-2020-A-STAR/
```

**Make directory for the project**

```
    (base) :~$ conda activate ScSmOP
    (ScSmOP) :~$ mkdir scRNA_PBMC5K
    (ScSmOP) :~$ cd scRNA_PBMC5K
    (ScSmOP) :~/scRNA_PBMC5K$
```

**Download scRNA-seq FASTQ files from 10x Genomics Datasets**

```
    (ScSmOP) :~/scRNA_PBMC5K$ wget https://s3-us-west-2.amazonaws.com/10x.files/samples/cell-exp/3.0.2/5k_pbmc_v3/5k_pbmc_v3_fastqs.tar
    (ScSmOP) :~/scRNA_PBMC5K$ tar -xvf 5k_pbmc_v3_fastqs.tar
    (ScSmOP) :~/scRNA_PBMC5K$ cd 5k_pbmc_v3_fastqs
    (ScSmOP) :~/scRNA_PBMC5K/5k_pbmc_v3_fastqs$ 
```

There were 3 types of reads: ***Read 1***, containing ***16 bp cell barcode*** (chromium barcode) from its first base pair, followed by a ***12 bp UMI***; ***Read 2***, containing ***91 bp transcript*** which need to be aligned to reference genome, Sample index I1 read which is not used.

```
    (ScSmOP) :~/scRNA_PBMC5K/5k_pbmc_v3_fastqs$ ls
    5k_pbmc_v3_S1_L001_I1_001.fastq.gz  5k_pbmc_v3_S1_L003_I1_001.fastq.gz
    5k_pbmc_v3_S1_L001_R1_001.fastq.gz  5k_pbmc_v3_S1_L003_R1_001.fastq.gz
    5k_pbmc_v3_S1_L001_R2_001.fastq.gz  5k_pbmc_v3_S1_L003_R2_001.fastq.gz
    5k_pbmc_v3_S1_L002_I1_001.fastq.gz  5k_pbmc_v3_S1_L004_I1_001.fastq.gz
    5k_pbmc_v3_S1_L002_R1_001.fastq.gz  5k_pbmc_v3_S1_L004_R1_001.fastq.gz
    5k_pbmc_v3_S1_L002_R2_001.fastq.gz  5k_pbmc_v3_S1_L004_R2_001.fastq.gz
```

**Run pipeline `scsmop.sh`**

```
    (ScSmOP) :~/scRNA_PBMC5K/5k_pbmc_v3_fastqs$ ~/ScSmOP/scsmop.sh scsmop.sh -t scrna_10x_v3 -n PBMC_5k -1 5k_pbmc_v3_S1_L001_R1_001.fastq.gz,5k_pbmc_v3_S1_L002_R1_001.fastq.gz,5k_pbmc_v3_S1_L003_R1_001.fastq.gz,5k_pbmc_v3_S1_L004_R1_001.fastq.gz -2 5k_pbmc_v3_S1_L001_R2_001.fastq.gz,5k_pbmc_v3_S1_L002_R2_001.fastq.gz,5k_pbmc_v3_S1_L003_R2_001.fastq.gz,5k_pbmc_v3_S1_L004_R2_001.fastq.gz -r ~/ScSmOP/RefGenome/refdata-gex-GRCh38-2020-A-STAR/ -@ 10
```

**Check finish**

```
    (ScSmOP) :~/scRNA_PBMC5K/5k_pbmc_v3_fastqs$ ls 
    01.BarcodeIden
    BarcodeIdentification.done 
    02.ReadAlign
    SequenceAlignment.done
    04.QualityAssess
    QualityAssessment.done
```

**Get statistic**

```
    (ScSmOP) :~/scRNA_PBMC5K/5k_pbmc_v3_fastqs$ cd 04.QualityAssess
    (ScSmOP) :~/scRNA_PBMC5K/5k_pbmc_v3_fastqs/04.QualityAssess$ cat PBMC_5k_final_stat.tsv
    Total_read_pairs 383941607
    Read_pairs_with_full_barcodes 375636262
    Fully_barcode_rate .978368
    Cell_count_at_fastq  1334303
    Cell_count_estimated 4544
    Total_gene_detected 23801
    Mean_gene_per_cell 2538
    Median_UMI_per_cell 8412
```

-----

### 2 ChIA-Drop

**Project description**

This library is prepared from S2 cells wich ChIA-Drop. GSM3347523 SRR7722051.

The reference genome selected is ***dm3***, and library name set to ***CHDP***.

**Suppose ScSmOP has been installed**
*If following elements are not available, please install by referencing ScSmOP Github Readme. <https://github.com/ZhengmzLab/ScSmOP>*

**Suppose ScSmOP pipeline has been installed @**
*<small>If downloaded ScSmOP through `wget`, the ScSmOP should be changed to ScSmOP-0.1.3 as ~/ScSmOP-0.1.3/</small>*

```
    ~/ScSmOP/
```

**Suppose bwa index has been generated @**

```
    ~/ScSmOP/RefGenome/bwa_dm3_index/
```

**Make directory for the project**

```
    (base) :~$ conda activate ScSmOP
    (ScSmOP) :~$ mkdir CHDP
    (ScSmOP) :~$ cd CHDP
    (ScSmOP) :~/CHDP$
```

**Download ChIA-Drop FASTQ files from NCBI**
**Prepare ChIA-Drop data need sratools installed first, refer to [sra-tools installation](#sra-install).*

```
    (ScSmOP) :~/CHDP$ prefetch SRR7722051
    (ScSmOP) :~/CHDP$ ln -s SRR7722051/SRR7722051.sra .
    (ScSmOP) :~/CHDP$ fastq-dump --split-files --gzip SRR7722051.sra
```

There were 2 types of reads: ***Read 1***, containing ***16 bp complex barcode*** (chromium barcode) from its first base pair, followed by a 8 bp spacer and ***127bp genomic*** fragment; ***Read 2***, containing ***151 bp genomic fragment***. Genomic fragment which need to be aligned to reference genome.

```
    (ScSmOP) :~/CHDP$ ls
    SRR7722051_1.fastq.gz
    SRR7722051_2.fastq.gz
    SRR7722051.sra
```

**Run pipeline `scsmop.sh`**

```
    (ScSmOP) :~/CHDP$ ~/ScSmOP/scsmop.sh scsmop.sh -t chiadrop -n CHDP -1 SRR7722051_1.fastq.gz -2 SRR7722051_2.fastq.gz -b ~/RefGenome/bwa_dm3_index/dm3.fa -s ~/ScSmOP/ChromSize/dm3.size.txt -@ 10
```

**Check finish**

```
    (ScSmOP) :~/CHDP$ ls 
    01.BarcodeIden
    BarcodeIdentification.done 
    02.ReadAlign
    SequenceAlignment.done
    03.GroupAndRefine
    GroupAndRefinement.done
    04.QualityAssess
    QualityAssessment.done
```

**Get statistic**

```
    (ScSmOP) :~/CHDP$ cd 04.QualityAssess
    (ScSmOP) :~/CHDP/04.QualityAssess$ cat CHDP_final_stat.tsv
    Total_read_pairs  71,667,907 
    Read_pairs_with_full_barcodes  66,940,410 
    Fully_barcode_rate 93.4%
    Complex_count_at_fastq  1,897,253 
    Total_fragments  5,860,456 
    Duplicated_fragments  - 
    Duplication_rate  - 
    Uniquely_mapped_reads  54,139,637 
    Refined_complex  3,932,230 
    F = 1  2,706,105 
    F = 2  831,839 
    F = 3  256,067 
    F = 4  81,755 
    F = 5  28,388 
    F = 6  11,400 
    F = 7  5,400 
    F = 8  2,982 
    F = 9  1,812 
    F = 10  1,285 
    F = 11  919 
    F = 12  687 
    F = 13  511 
    F = 14  420 
    F = 15  376 
    F > 15  2,284 
    (ScSmOP) :~/CHDP/04.QualityAssess$ ls

```

### 3 SPRITE

**Project description**

This library is prepared from human B-lymphoblastoids GM12878 cell line with SPRITE. GSM3154194 SRR7216005

The reference genome we selected is ***hg38***, and library name set to ***SPRITE***.

**Suppose ScSmOP has been installed**
*If following elements are not available, please install by referencing ScSmOP Github Readme. <https://github.com/ZhengmzLab/ScSmOP>*

**Suppose ScSmOP pipeline has been installed @**
*<small>If downloaded ScSmOP through `wget`, the ScSmOP should be changed to ScSmOP-0.1.3 as ~/ScSmOP-0.1.3/</small>*

```
    ~/ScSmOP/
```

**Suppose BWA index has been generated @**

```
    ~/ScSmOP/RefGenome/bwa_hg38_index/
```

**Make directory for the project**

```
    (base) :~$ conda activate ScSmOP
    (ScSmOP) :~$ mkdir SPRITE
    (ScSmOP) :~$ cd SPRITE
    (ScSmOP) :~/SPRITE$
```

**Download SPRITE FASTQ files from NCBI**

```
    (ScSmOP) :~/SPRITE$ prefetch SRR7216005
    (ScSmOP) :~/SPRITE$ ln -s SRR7216005/SRR7216005.sra .
    (ScSmOP) :~/SPRITE$ fastq-dump --split-files --gzip SRR7216005.sra
```

There were 2 types of reads: ***Read 1***, containing ***8 bp tag DPM*** from its first base pair, followed by a ***142 bp genomic fragment***; ***Read 2***, containing ***9-12 bp tag Y*** followed by ***15 bp tag ODD***, followed by ***15 bp tag EVEN*** followed by ***15bp tag ODD***. All the tag consist of a barcode labeling complexes. Genomic fragment need to be aligned to reference genome.

```
    (ScSmOP) :~/SPRITE$ ls
    SRR7216005_1.fastq.gz
    SRR7216005_2.fastq.gz
    SRR7216005.sra
```

**Run pipeline `scsmop.sh`**

```
    (ScSmOP) :~/SPRITE$ ~/ScSmOP/scsmop.sh scsmop.sh -t sprite -n SPRITE -1 SRR7216005_1.fastq.gz -2 SRR7216005_2.fastq.gz -b ~/RefGenome/bwa_hg38_index/hg38.fa -@ 10
```

**Check finish**

```
    (ScSmOP) :~/SPRITE$ ls 
    01.BarcodeIden
    BarcodeIdentification.done 
    02.ReadAlign
    SequenceAlignment.done
    04.QualityAssess
    QualityAssessment.done
```

**Get statistic**

```
    (ScSmOP) :~/SPRITE$ cd 04.QualityAssess
    (ScSmOP) :~/SPRITE/04.QualityAssess$ cat SPRITE_final_stat.tsv
    Total_read_pairs 44417751
    Read_pairs_with_full_barcodes 27219050
    Fully_barcode_rate .612796
    Complex_count_at_fastq  7132895
    Uniquely_mapped_reads 14917131
    Total_fragments 12959501
    Duplicated_fragments 3700046
    Duplication_rate .285508
    Total_qualified_fragment 4148651
    F = 1 3082301
    F = 2 556278
    F = 3 198932
    F = 4 97755
    F = 5 56534
    F = 6 35867
    F = 7 24160
    F = 8 17006
    F = 9 12701
    F = 10 9522
    F = 11 7643
    F = 12 6044
    F = 13 4968
    F = 14 4000
    F = 15 3234
    F > 15 31706
```

-----

### 4 RNA-DNA SPRITE

**Project description**

This library is prepared from mESC cells with RNA-DNA SPRITE. GSM4579992 SRR11892191

The reference genome we selected is ***mm10***, and library name set to ***rdSPRITE***.

**Suppose ScSmOP has been installed**
*If following elements are not available, please install by referencing ScSmOP Github Readme. <https://github.com/ZhengmzLab/ScSmOP>*

**Suppose ScSmOP pipeline has been installed @**
*<small>If downloaded ScSmOP through `wget`, the ScSmOP should be changed to ScSmOP-0.1.3 as ~/ScSmOP-0.1.3/</small>*

```
    ~/ScSmOP/
```

**Suppose BWA index has been generated @**

```
    ~/ScSmOP/RefGenome/bwa_mm10_index/
```

**Suppose STAR index has been generated @**

```
    ~/ScSmOP/RefGenome/refdata-gex-mm10-2020-A-STAR/
```

**Make directory for the project**

```
    (base) :~$ conda activate ScSmOP
    (ScSmOP) :~$ mkdir rdSPRITE
    (ScSmOP) :~$ cd rdSPRITE
    (ScSmOP) :~/rdSPRITE$
```

**Download rdSPRITE FASTQ files from NCBI**
**Prepare ChIA-Drop data need sratools installed first, refer to [sra-tools installation](#sra-install).*

```
    (ScSmOP) :~/rdSPRITE$ prefetch SRR11892191
    (ScSmOP) :~/rdSPRITE$ ln -s SRR11892191/SRR11892191 .
    (ScSmOP) :~/rdSPRITE$ fastq-dump --split-files --gzip SRR11892191.sra
```

There were 2 types of reads: ***Read 1***, containing ***150 bp genomic fragment***; ***Read 2***, containing ***9-12 bp tag Y*** followed by ***15 bp tag ODD***, followed by ***15 bp tag EVEN***, followed by ***15bp tag ODD***, followed by ***14 bp tag DPM*** if the fragment is ***DNA***, ***14 bp tag RPM*** if the fragment is ***cDNA***. All the tag consist of a barcode labeling complexes. Genomic fragment need to be aligned to reference genome.

```
    (ScSmOP) :~/rdSPRITE$ ls
    SRR11892191_1.fastq.gz
    SRR11892191_2.fastq.gz
    SRR11892191.sra
```

**Run pipeline `scsmop.sh`**

```
    (ScSmOP) :~/rdSPRITE$ ~/ScSmOP/scsmop.sh -t rdsprite -n rdSPRITE -1 SRR11892191_1.fastq.gz -2 SRR11892191_2.fastq.gz -b ~/RefGenome/bwa_mm10_index/mm10.fa -r ~/ScSmOP/RefGenome/refdata-gex-mm10-2020-A-STAR/ -@ 10
```

**Check finish**

```
    (ScSmOP) :~/rdSPRITE$ ls 
    01.BarcodeIden
    BarcodeIdentification.done 
    02.ReadAlign
    SequenceAlignment.done
    04.QualityAssess
    QualityAssessment.done
```

**Get statistic**

```
    (ScSmOP) :~/rdSPRITE$ cd 04.QualityAssess
    (ScSmOP) :~/rdSPRITE/04.QualityAssess$ cat rdSPRITE_final_stat.tsv
    Total_read_pairs  32,046,207 
    Read_pairs_with_full_barcode  20,548,965 
    DNA_read_pairs_with_full_barcode  17,143,610 
    RNA_read_pairs_with_full_barcode  3,405,355 
    Fully_barcode_rate 64.1%
    Uniquely_mapped_DNA_reads  13,147,325 
    Uniquely_mapped_RNA_reads  1,222,522 
    DNA_fragments  13,147,325 
    RNA_fragments  1,222,522 
    DNA_duplicated_fragments  5,145,732 
    RNA_duplicated_fragments  502,977 
    DNA_duplicate_rate 39.1%
    RNA_duplicate_rate 41.1%
    DNA_complex  4,365,209 
    F = 1  3,725,908 
    F = 2  397,707 
    F = 3  94,890 
    F = 4  39,544 
    F = 5  21,932 
    F = 6  14,349 
    F = 7  10,107 
    F = 8  7,737 
    F = 9  5,958 
    F = 10  4,860 
    F = 11  3,993 
    F = 12  3,293 
    F = 13  2,846 
    F = 14  2,412 
    F = 15  2,121 
    F > 15  27,550 
    RNA_complex  605,053 
    F = 1  569,287 
    F = 2  26,203 
    F = 3  4,394 
    F = 4  1,703 
    F = 5  841 
    F = 6  513 
    F = 7  363 
    F = 8  256 
    F = 9  196 
    F = 10  120 
    F = 11  130 
    F = 12  88 
    F = 13  93 
    F = 14  64 
    F = 15  51 
    F > 15  749 
```

-----

### 5 scSPRITE

**Project description**

This library is prepared from mESC cells with scSPRITE. GSM4669508 SRR12212044 taking the first 10,000,000 reads.

The reference genome we selected is ***mm10***, and library name set to ***scSPRITE***.

**Suppose ScSmOP has been installed**
*If following elements are not available, please install by referencing ScSmOP Github Readme. <https://github.com/ZhengmzLab/ScSmOP>*

**Suppose ScSmOP pipeline has been installed @**
*<small>If downloaded ScSmOP through `wget`, the ScSmOP should be changed to ScSmOP-0.1.3 as ~/ScSmOP-0.1.3/</small>*

```
    ~/ScSmOP/
```

**Suppose STAR index has been generated @**

```
    ~/ScSmOP/RefGenome/refdata-gex-GRCh38-2020-A-STAR/
```

**Make directory for the project**

```
    (base) :~$ conda activate ScSmOP
    (ScSmOP) :~$ mkdir scSPRITE
    (ScSmOP) :~$ cd scSPRITE
    (ScSmOP) :~/scSPRITE$
```

**Download scSPRITE FASTQ files from NCBI**
**Prepare ChIA-Drop data need sratools installed first, refer to [sra-tools installation](#sra-install).*

```
    (ScSmOP) :~/scSPRITE$ prefetch SRR12212044
    (ScSmOP) :~/scSPRITE$ ln -s SRR12212044/SRR12212044.sra .
    (ScSmOP) :~/scSPRITE$ fastq-dump --split-files --gzip -X 10000000 SRR12212044.sra
```

There were 2 types of reads: ***Read 1***, containing ***150 bp genomic fragment***; Read 2, containing ***9-12 bp tag Y*** followed by ***15 bp tag ODD***, followed by ***15 bp tag EVEN*** followed by ***15bp tag ODD***, followed by ***26 bp tag DPM***. All the tag consist of a barcode labeling complexes, the last 3 tag EVEN, ODD, DPM together labeling cells. Genomic fragment need to be aligned to reference genome.

```
    (ScSmOP) :~/scSPRITE$ ls
    SRR12212044_1.fastq.gz
    SRR12212044_2.fastq.gz
    SRR12212044.sra
```

**Run pipeline `scsmop.sh`**

```
    (ScSmOP) :~/scSPRITE$ ~/ScSmOP/scsmop.sh -t rdsprite -n scSPRITE -1 SRR12212044_1.fastq.gz -2 SRR12212044_2.fastq.gz -b ~/RefGenome/bwa_mm10_index/mm10.fa -@ 10
```

**Check finish**

```
    (ScSmOP) :~/scSPRITE$ ls 
    01.BarcodeIden
    BarcodeIdentification.done 
    02.ReadAlign
    SequenceAlignment.done
    04.QualityAssess
    QualityAssessment.done
```

**Get statistic**

```
    (ScSmOP) :~/scSPRITE$ cd 04.QualityAssess
    (ScSmOP) :~/scSPRITE/04.QualityAssess$ cat scSPRITE_final_stat.tsv
    Total_read_pairs   10,000,000 
    Read_pairs_with_full_barcodes   4,928,398 
    Fully_barcode_rate  49.3%
    Cell_count_at_fastq   12,753 
    Complex_count_at_fastq   1,318,183 
    Uniquely_mapped_reads   4,136,559 
    Total_fragments   4,136,559 
    Duplicated_fragments   463,435 
    Duplication_rate  11.2%
    Total_qualified_fragment   1,182,359 
    F = 1   1,010,982 
    F = 2   79,009 
    F = 3   26,661 
    F = 4   14,361 
    F = 5   9,277 
    F = 6   6,316 
    F = 7   4,751 
    F = 8   3,708 
    F = 9   2,924 
    F = 10   2,395 
    F = 11   1,952 
    F = 12   1,617 
    F = 13   1,421 
    F = 14   1,204 
    F = 15   1,095 
    F > 15   14,686 
```

### 6 10× Genomics (V1) Single Cell ATAC

**Project description**

Library is prepared following the Chromium Next GEM Single Cell ATAC Reagent Kits v1.1 (User Guide CG000209 Rev A). 500 Peripheral Blood Mononuclear Cells (PBMCs) from a Healthy Donor (v1 chemistry) <https://www.10xgenomics.com/resources/datasets/500-peripheral-blood-mononuclear-cells-pbm-cs-from-a-healthy-donor-next-gem-v-1-1-1-1-standard-2-0-0>.

The reference genome we selected is ***hg38***, and library name set to ***PBMC***.

**Suppose ScSmOP has been installed**
*If following elements are not available, please install by referencing ScSmOP Github Readme. <https://github.com/ZhengmzLab/ScSmOP>*

**Suppose ScSmOP pipeline has been installed @**
*<small>If downloaded ScSmOP through `wget`, the ScSmOP should be changed to ScSmOP-0.1.3 as ~/ScSmOP-0.1.3/</small>*

```
    ~/ScSmOP/
```

**Suppose BWA index has been generated @**

```
    ~/ScSmOP/RefGenome/bwa_hg38_index/
```

**Make directory for the project**

```
    (base) :~$ conda activate ScSmOP
    (ScSmOP) :~$ mkdir PBMC
    (ScSmOP) :~$ cd PBMC
    (ScSmOP) :~/PBMC$
```

**Download scRNA-seq FASTQ files from 10x Genomics Datasets**

```
    (ScSmOP) :~/PBMC$ wget https://cf.10xgenomics.com/samples/cell-atac/2.0.0/atac_pbmc_500_nextgem/atac_pbmc_500_nextgem_fastqs.tar
    (ScSmOP) :~/PBMC$ tar -xvf atac_pbmc_500_nextgem_fastqs.tar
    (ScSmOP) :~/PBMC$ cd atac_pbmc_500_nextgem_fastqs
    (ScSmOP) :~/PBMC/atac_pbmc_500_nextgem_fastqs$ 
```

There were 3 types of reads: ***Read 1***, containing ***50 bp genomic fragments*** from its first base pair; ***Read 2***, containing ***16 bp cell barcode*** from its first base pair; ***Read 3*** contain ***49 bp genomic fragments*** from its first base pair. Genomic fragments need to be aligned to reference genome.

```
    (ScSmOP) :~/PBMC/atac_pbmc_500_nextgem_fastqs$ ls
    atac_pbmc_500_nextgem_S1_L001_I1_001.fastq.gz  atac_pbmc_500_nextgem_S1_L002_I1_001.fastq.gz
    atac_pbmc_500_nextgem_S1_L001_R1_001.fastq.gz  atac_pbmc_500_nextgem_S1_L002_R1_001.fastq.gz
    atac_pbmc_500_nextgem_S1_L001_R2_001.fastq.gz  atac_pbmc_500_nextgem_S1_L002_R2_001.fastq.gz
    atac_pbmc_500_nextgem_S1_L001_R3_001.fastq.gz  atac_pbmc_500_nextgem_S1_L002_R3_001.fastq.gz
```

**Run pipeline `scsmop.sh`**

```
    (ScSmOP) :~/PBMC/atac_pbmc_500_nextgem_fastqs$ ~/ScSmOP/scsmop.sh -t scatac_10x_v1 -n PBMC -1 atac_pbmc_500_nextgem_S1_L001_R1_001.fastq.gz,atac_pbmc_500_nextgem_S1_L002_R1_001.fastq.gz -2 atac_pbmc_500_nextgem_S1_L001_R2_001.fastq.gz,atac_pbmc_500_nextgem_S1_L002_R2_001.fastq.gz -3 atac_pbmc_500_nextgem_S1_L001_R3_001.fastq.gz,atac_pbmc_500_nextgem_S1_L002_R3_001.fastq.gz -b ~/ScSmOP/RefGenome/bwa_hg38_index/ -s ~/ScSmOP/ChromSize/hg38.size.txt -@ 10
```

**Check finish**

```
    (ScSmOP) :~/PBMC/atac_pbmc_500_nextgem_fastqs$ ls 
    01.BarcodeIden
    BarcodeIdentification.done 
    02.ReadAlign
    SequenceAlignment.done
    04.QualityAssess
    QualityAssessment.done
```

**Get statistic**

```
    (ScSmOP) :~/PBMC/atac_pbmc_500_nextgem_fastqs$ cd 04.QualityAssess
    (ScSmOP) :~/PBMC/atac_pbmc_500_nextgem_fastqs/04.QualityAssess$ cat PBMC_final_stat.tsv
    Total_read_pairs  33,535,381 
    Read_pairs_with_full_barcodes  32,892,355 
    Fully_barcode_rate 98.1%
    Cell_count_at_fastq  249,760 
    Total_fragments  30,210,509 
    Duplicated_fragments  19,198,093 
    Duplication_rate 63.5%
    Fragments_overlap_peak  8,202,080 
    Peak_count  68,106 
    Cell_count  484 
```

### 7 Chromium Single Cell Multiome ATAC + Gene Expression

**Project description**

Cryopreserved human peripheral blood mononuclear cells (PBMCs) from a healthy female donor aged 25 were obtained by 10x Genomics from AllCells.

Nuclei were isolated as described in the Demonstrated Protocol- Nuclei Isolation for Single Cell Multiome ATAC + Gene Expression Sequencing (CG000365 Rev A).

Paired ATAC and Gene Expression libraries were generated from the isolated nuclei as described in the Chromium Next GEM Single Cell Multiome ATAC + Gene Expression User Guide (CG000338 Rev A) and sequenced on Illumina Novaseq 6000 v1 Kit (Forward Strand Dual-Index Workflow). <https://s3-us-west-2.amazonaws.com/10x.files/samples/cell-arc/2.0.0/pbmc_unsorted_3k/pbmc_unsorted_3k_fastqs.tar>

The reference genome we selected is ***hg38***, and library name set to ***PBMC***.

**Suppose ScSmOP has been installed**
*If following elements are not available, please install by referencing ScSmOP Github Readme. <https://github.com/ZhengmzLab/ScSmOP>*

**Suppose ScSmOP pipeline has been installed @**
*<small>If downloaded ScSmOP through `wget`, the ScSmOP should be changed to ScSmOP-0.1.3 as ~/ScSmOP-0.1.3/</small>*

```
    ~/ScSmOP/
```

**Suppose BWA index has been generated @**

```
    ~/ScSmOP/RefGenome/bwa_hg38_index/
```

**Suppose STAR index has been generated @**

```
    ~/ScSmOP/RefGenome/refdata-gex-GRCh38-2020-A-STAR/
```

**Make directory for the project**

```
    (base) :~$ conda activate ScSmOP
    (ScSmOP) :~$ mkdir PBMC_ARC
    (ScSmOP) :~$ cd PBMC_ARC
    (ScSmOP) :~/PBMC_ARC$
```

**Download scRNA-seq FASTQ files from 10x Genomics Datasets**

```
    (ScSmOP) :~/PBMC_ARC$ wget https://s3-us-west-2.amazonaws.com/10x.files/samples/cell-arc/2.0.0/pbmc_unsorted_3k/pbmc_unsorted_3k_fastqs.tar
    (ScSmOP) :~/PBMC_ARC$ tar -xvf pbmc_unsorted_3k_fastqs.tar
    (ScSmOP) :~/PBMC_ARC$ cd pbmc_unsorted_3k_fastqs
    (ScSmOP) :~/PBMC_ARC/pbmc_unsorted_3k_fastqs$ 
```

There were 5 types of reads: 

***ATAC***: ***Read 1***, containing ***50 bp genomic fragments*** from its first base pair; ***Read 2***, containing ***16 bp cell barcode*** from its first base pair; ***Read 3*** contain ***49 bp genomic fragments*** from its first base pair. Genomic fragments need to be aligned to reference genome. 

***RNA***: There were 2 types of reads: ***Read 1***, containing ***16 bp cell barcode*** (chromium barcode) from its first base pair, followed by a ***12 bp UMI***; ***Read 2***, containing ***91 bp transcript*** which need to be aligned to reference genome.

```
    (ScSmOP) :~/PBMC_ARC/pbmc_unsorted_3k_fastqs$ ls atac
    pbmc_unsorted_3k_S3_L001_R1_001.fastq.gz pbmc_unsorted_3k_S3_L001_R2_001.fastq.gz
    pbmc_unsorted_3k_S3_L001_R3_001.fastq.gz
    (ScSmOP) :~/PBMC_ARC/pbmc_unsorted_3k_fastqs$ ls gex
    pbmc_unsorted_3k_S3_L003_R1_001.fastq.gz pbmc_unsorted_3k_S3_L003_R2_001.fastq.gz
```

**Run pipeline `scsmop.sh`**

```
    (ScSmOP) :~/PBMC_ARC/pbmc_unsorted_3k_fastqs$ ~/ScSmOP/scsmop.sh -t scarc_10x_v1 -n PBMC -1 atac/pbmc_unsorted_3k_S3_L001_R1_001.fastq.gz -2 atac/pbmc_unsorted_3k_S3_L001_R2_001.fastq.gz -3 atac/pbmc_unsorted_3k_S3_L001_R3_001.fastq.gz -4 gex/pbmc_unsorted_3k_S3_L003_R1_001.fastq.gz -5 gex/pbmc_unsorted_3k_S3_L003_R2_001.fastq.gz -b ~/ScSmOP/RefGenome/bwa_hg38_index/ -r ~/ScSmOP/RefGenome/refdata-gex-GRCh38-2020-A-STAR/ -s ~/ScSmOP/ChromSize/hg38.size.txt -@ 10
```

**Check finish**

```
    (ScSmOP) :~/PBMC_ARC/pbmc_unsorted_3k_fastqs$ ls 
    RNAResult
    ATACResult
    (ScSmOP) :~/PBMC_ARC/pbmc_unsorted_3k_fastqs$ ls RNAResult
    01.BarcodeIden
    BarcodeIdentification.done 
    02.ReadAlign
    SequenceAlignment.done
    04.QualityAssess
    QualityAssessment.done
    (ScSmOP) :~/PBMC_ARC/pbmc_unsorted_3k_fastqs$ ls ATACResult
    01.BarcodeIden
    BarcodeIdentification.done 
    02.ReadAlign
    SequenceAlignment.done
    04.QualityAssess
    QualityAssessment.done
```

**Get statistic**

```
    (ScSmOP) :~/PBMC_ARC/pbmc_unsorted_3k_fastqs$ cd ATACResult/04.QualityAssess
    (ScSmOP) :~/PBMC_ARC/pbmc_unsorted_3k_fastqs/ATACResult/04.QualityAssess$ cat PBMC_ARC_final_stat.tsv
    Total_read_pairs  82,781,574 
    Read_pairs_with_full_barcodes  80,598,161 
    Fully_barcode_rate 97.4%
    Cell_count_at_fastq  495,494 
    Total_fragments  70,185,372 
    Duplicated_fragments  12,441,889 
    Duplication_rate 17.7%
    Fragments_overlap_peak  56,468,640 
    Peak_count  221,238 
    Cell_count  2,190 
    (ScSmOP) :~/PBMC_ARC/pbmc_unsorted_3k_fastqs$ cd ../../RNAResult/04.QualityAssess
    (ScSmOP) :~/PBMC_ARC/pbmc_unsorted_3k_fastqs/RNAResult/04.QualityAssess$ cat PBMC_ARC_final_stat.tsv
    Total_read_pairs  170,301,081 
    Read_pairs_with_full_barcodes  162,198,018 
    Fully_barcode_rate 95.2%
    Cell_count_at_fastq  420,955 
    Cell_count_estimated  2,963 
    Total_gene_detected  23,746 
    Mean_gene_per_cell  845 
    Median_UMI_per_cell  1,591 
```

### 8 Visum Spatial Gene Expression

**Project description**

10X Genomics obtained fresh frozen mouse olfactory bulb tissue from BioIVT. The tissue was embedded and cryosectioned as described in Visium Spatial Protocols – Tissue Preparation Guide (Demonstrated Protocol CG000240). Tissue sections of 10µm were placed on Visium Gene Expression slides, then fixed and stained following Methanol Fixation, H&E Staining & Imaging for Visium Spatial Protocols (CG000160).

The Visium Gene Expression library was prepared as described in the Visium Spatial Reagent Kits User Guide (CG000239 Rev D). <https://cf.10xgenomics.com/samples/spatial-exp/2.0.0/Visium_Mouse_Olfactory_Bulb/Visium_Mouse_Olfactory_Bulb_fastqs.tar>.

Only processed Gene expression part, no image process performed.

The reference genome we selected is ***hg38***, and library name set to ***PBMC***.

**Suppose ScSmOP has been installed**
*If following elements are not available, please install by referencing ScSmOP Github Readme. <https://github.com/ZhengmzLab/ScSmOP>*

**Suppose ScSmOP pipeline has been installed @**
*<small>If downloaded ScSmOP through `wget`, the ScSmOP should be changed to ScSmOP-0.1.3 as ~/ScSmOP-0.1.3/</small>*

```
    ~/ScSmOP/
```

**Suppose STAR index has been generated @**

```
    ~/ScSmOP/RefGenome/refdata-gex-GRCh38-2020-A-STAR/
```

**Make directory for the project**

```
    (base) :~$ conda activate ScSmOP
    (ScSmOP) :~$ mkdir Spatial
    (ScSmOP) :~$ cd Spatial
    (ScSmOP) :~/Spatial$
```

**<big>Download scRNA-seq FASTQ files from 10x Genomics Datasets</big>**

```
    (ScSmOP) :~/Spatial$ wget https://cf.10xgenomics.com/samples/spatial-exp/2.0.0/Visium_Mouse_Olfactory_Bulb/Visium_Mouse_Olfactory_Bulb_fastqs.tar
    (ScSmOP) :~/Spatial$ tar -xvf Visium_Mouse_Olfactory_Bulb_fastqs.tar
    (ScSmOP) :~/Spatial$ cd Visium_Mouse_Olfactory_Bulb_fastqs
    (ScSmOP) :~/Spatial/Visium_Mouse_Olfactory_Bulb_fastqs$ 
```

There were 2 types of reads: ***Read 1***, containing ***16 bp spatial barcode*** (chromium barcode) from its first base pair, followed by a ***12 bp UMI***; ***Read 2***, containing ***91 bp transcript*** which need to be aligned to reference genome.

```
    (ScSmOP) :~/Spatial/Visium_Mouse_Olfactory_Bulb_fastqs$ ls
    5k_pbmc_v3_S1_L001_I1_001.fastq.gz  5k_pbmc_v3_S1_L003_I1_001.fastq.gz
    5k_pbmc_v3_S1_L001_R1_001.fastq.gz  5k_pbmc_v3_S1_L003_R1_001.fastq.gz
    5k_pbmc_v3_S1_L001_R2_001.fastq.gz  5k_pbmc_v3_S1_L003_R2_001.fastq.gz
    5k_pbmc_v3_S1_L002_I1_001.fastq.gz  5k_pbmc_v3_S1_L004_I1_001.fastq.gz
    5k_pbmc_v3_S1_L002_R1_001.fastq.gz  5k_pbmc_v3_S1_L004_R1_001.fastq.gz
    5k_pbmc_v3_S1_L002_R2_001.fastq.gz  5k_pbmc_v3_S1_L004_R2_001.fastq.gz
```

**Run pipeline `scsmop.sh`**

```
    (ScSmOP) :~/Spatial/Visium_Mouse_Olfactory_Bulb_fastqs$ ~/ScSmOP/scsmop.sh scsmop.sh -t scrna_10x_v3 -n Spatial -1 5k_pbmc_v3_S1_L001_R1_001.fastq.gz,5k_pbmc_v3_S1_L002_R1_001.fastq.gz,5k_pbmc_v3_S1_L003_R1_001.fastq.gz,5k_pbmc_v3_S1_L004_R1_001.fastq.gz -2 R2.fq -2 5k_pbmc_v3_S1_L001_R2_001.fastq.gz,5k_pbmc_v3_S1_L002_R2_001.fastq.gz,5k_pbmc_v3_S1_L003_R2_001.fastq.gz,5k_pbmc_v3_S1_L004_R2_001.fastq.gz -r ~/ScSmOP/RefGenome/refdata-gex-GRCh38-2020-A-STAR/ -@ 10
```

**Check finish**

```
    (ScSmOP) :~/Spatial/Visium_Mouse_Olfactory_Bulb_fastqs$ ls 
    01.BarcodeIden
    BarcodeIdentification.done 
    02.ReadAlign
    SequenceAlignment.done
    04.QualityAssess
    QualityAssessment.done
```

**Get statistic**

```
    (ScSmOP) :~/Spatial/Visium_Mouse_Olfactory_Bulb_fastqs$ cd 04.QualityAssess
    (ScSmOP) :~/Spatial/Visium_Mouse_Olfactory_Bulb_fastqs/04.QualityAssess$ cat Spatial_final_stat.tsv
    Number of Reads 46,878,299
    Reads With Valid Barcodes 45,617,284
    Fully_barcode_rate 97.3%
    Unique Reads in Spot Mapped to Gene 6,315,431
    Estimated Number of Spot 1,049
    Total Gene Detected 14,567
    Median Gene per Spot 1,540
    Median UMI per Spot 3,411
```

### 9 10× Genomics (V3) Single Cell Gene Expression (parallel with universc)

**Project description**

This library is prepared from universc (Nature Communication) 10× 3.0.0 <https://github.com/minoda-lab/universc/tree/master/test/shared/cellranger-tiny-fastq/3.0.0>.

The reference genome we selected is ***tinyref***, and library name set to ***PBMC***.

**Suppose ScSmOP has been installed**
*If following elements are not available, please install by referencing ScSmOP Github Readme. <https://github.com/ZhengmzLab/ScSmOP>*

**Suppose ScSmOP pipeline has been installed @**
*<small>If downloaded ScSmOP through `wget`, the ScSmOP should be changed to ScSmOP-0.1.3 as ~/ScSmOP-0.1.3/</small>*

```
    ~/ScSmOP/
```

**Suppose STAR index has been generated @**

```
    ~/ScSmOP/RefGenome/tinyrefcellrange3/
```

**Make directory for the project**

```
    (base) :~$ conda activate ScSmOP
    (ScSmOP) :~$ mkdir PBMC_test
    (ScSmOP) :~$ cd PBMC_test
    (ScSmOP) :~/PBMC_test$
```

**Download scRNA-seq FASTQ files from universc github repo**

```
    # Download the data from github: https://github.com/minoda-lab/universc/tree/master/test/shared/cellranger-tiny-fastq/3.0.0. 
```

There were 2 types of reads: ***Read 1***, containing ***16 bp cell barcode*** (chromium barcode) from its first base pair, followed by a ***12 bp UMI***; ***Read 2***, containing ***91 bp transcript*** which need to be aligned to reference genome.

```
    (ScSmOP) :~/PBMC_test$ ls
    tinygex_S1_L001_I1_001.fastq.gz
    tinygex_S1_L001_R1_001.fastq.gz
    tinygex_S1_L001_R2_001.fastq.gz
    tinygex_S1_L002_I1_001.fastq.gz
    tinygex_S1_L002_R1_001.fastq.gz
    tinygex_S1_L002_R2_001.fastq.gz
```

**Run pipeline `scsmop.sh`**

```
    (ScSmOP) :~/PBMC_test$ ~/ScSmOP/scsmop.sh scsmop.sh -t scrna_10x_v3 -n PBMC_test -1 tinygex_S1_L001_R1_001.fastq.gz,tinygex_S1_L002_R1_001.fastq.gz -2 tinygex_S1_L001_R2_001.fastq.gz,tinygex_S1_L002_R2_001.fastq.gz -r ~/ScSmOP/RefGenome/tinyrefcellrange3/ -@ 10
```

**Check finish**

```
    (ScSmOP) :~/PBMC_test$ ls 
    01.BarcodeIden
    BarcodeIdentification.done 
    02.ReadAlign
    SequenceAlignment.done
    04.QualityAssess
    QualityAssessment.done
```

**Get statistic**

```
    (ScSmOP) :~/PBMC_test$ cd 04.QualityAssess
    (ScSmOP) :~/PBMC_test/04.QualityAssess$ cat PBMC_5k_final_stat.tsv
    Total_read_pairs 461083
    Read_pairs_with_full_barcodes 437122
    Fully_barcode_rate .948033
    Cell_count_at_fastq  11946
    Cell_count_estimated 1106
    Total_gene_detected 202
    Mean_gene_per_cell 21
    Median_UMI_per_cell 29
```

### 10 Drop-seq (parallel with universc)

**Project description**

This library is prepared from universc (Nature Communication) Drop-seq <https://github.com/minoda-lab/universc/tree/master/test/shared/dropseq-test>.

The reference genome we selected is ***tinyref***, and library name set to ***Dropseq***.

**Suppose ScSmOP has been installed**
*If following elements are not available, please install by referencing ScSmOP Github Readme. <https://github.com/ZhengmzLab/ScSmOP>*

**Suppose ScSmOP pipeline has been installed @**
*<small>If downloaded ScSmOP through `wget`, the ScSmOP should be changed to ScSmOP-0.1.3 as ~/ScSmOP-0.1.3/</small>*

```
    ~/ScSmOP/
```

**Suppose STAR index has been generated @**

```
    ~/ScSmOP/RefGenome/tinyrefcellrange3/
```

**Make directory for the project**

```
    (base) :~$ conda activate ScSmOP
    (ScSmOP) :~$ mkdir Dropseq
    (ScSmOP) :~$ cd Dropseq
    (ScSmOP) :~/Dropseq$
```

**<big>Download scRNA-seq FASTQ files from universc github repo</big>**

```
    # prepare the data as described at https://github.com/minoda-lab/universc/tree/master/test/shared/dropseq-test. 
```

There were 2 types of reads: Read 1, containing 12 bp cell barcode (chromium barcode) from its first base pair, followed by a 8 bp UMI; Read 2, containing variable lenghth of base pair of transcript which need to be aligned to reference genome.

```
    (ScSmOP) :~/Dropseq$ ls
    SRR1873277_Sample1_R1.fastq.gz
    SRR1873277_Sample1_R2.fastq.gz
```

**Run pipeline `scsmop.sh`**

```
    (ScSmOP) :~/Dropseq$ ~/ScSmOP/scsmop.sh scsmop.sh -t scrna_dropseq -n Dropseq -1 SRR1873277_Sample1_R1.fastq.gz -2 SRR1873277_Sample1_R2.fastq.gz -r ~/ScSmOP/RefGenome/tinyrefcellrange3/ -@ 10
```

**Check finish**

```
    (ScSmOP) :~/Dropseq$ ls 
    01.BarcodeIden
    BarcodeIdentification.done 
    02.ReadAlign
    SequenceAlignment.done
    04.QualityAssess
    QualityAssessment.done
```

**Get statistic**

```
    (ScSmOP) :~/Dropseq$ cd 04.QualityAssess
    (ScSmOP) :~/Dropseq/04.QualityAssess$ cat Dropseq_final_stat.tsv
    Total_read_pairs 29265
    Read_pairs_with_full_barcodes 29265
    Fully_barcode_rate 1.000000
    Cell_count_at_fastq  6828
    Cell_count_estimated 278
    Total_gene_detected 148
    Mean_gene_per_cell 22
    Median_UMI_per_cell 40
```

### 11 DIY

**Project description**

Library was constructed by processing GM12878 cells using 10× Genomics Single Cell Multiome ATAC + Gene Expression kit. Then loaded to Chromium platform to amplify RNA. So, the library is a 10× Genomics Single Cell Gene Expression library but the barcodes are from 10× Genomics Single Cell Multiome ATAC + Gene Expression’s Gene Expression part.

The reference genome we selected is ***hg38***, and library name set to ***SHG023***.

**Suppose ScSmOP has been installed**
*If following elements are not available, please install by referencing ScSmOP Github Readme. <https://github.com/ZhengmzLab/ScSmOP>*

**Suppose ScSmOP pipeline has been installed @**
*<small>If downloaded ScSmOP through `wget`, the ScSmOP should be changed to ScSmOP-0.1.3 as ~/ScSmOP-0.1.3/</small>*

```
    ~/ScSmOP/
```

**Suppose STAR index has been generated @**

```
    ~/ScSmOP/RefGenome/refdata-gex-GRCh38-2020-A-STAR/
```

**Make directory for the project**

```
    (base) :~$ conda activate ScSmOP
    (ScSmOP) :~$ mkdir SHG023
    (ScSmOP) :~$ cd SHG023
    (ScSmOP) :~/SHG023$
```

**Download scRNA-seq FASTQ files from Google drive**

```
    # prepare the data as described at https://github.com/minoda-lab/universc/tree/master/test/shared/dropseq-test. 
```

---

***Read 1***, containing ***16 bp cell barcode*** from its first base pair, followed by a ***12 bp UMI***, ***34 bp PolyT tail***, ***88 bp transcript***; ***Read 2***, containing ***150 bp transcript*** which need to be aligned to reference genome; I5, I7 containing sample index to distinguish different samples, but this library just has one sample, so they are not used.

---

[Read structure](image/read-structure.png)

```
    (ScSmOP) :~/SHG023$ ls
    SHG203_S1_L004_R1_001.fastq.gz
    SHG203_S1_L004_R2_001.fastq.gz
    SHG203_S1_L004_I1_001.fastq.gz
    SHG203_S1_L004_I2_001.fastq.gz
```

**<big>There are two ways to process such library:</big>**

***[Type 1](#type-1):*** Ignore the PloyA tail and 88bp transcripts in Read 1. Then the library will have same read structure as 10× Genomics (V3) Single Cell Gene Expression with different barcode whitelist, then process the library as a scrna_10x_v3 library.

***[Type 2](#type-2):*** DIY a new configuration file specific for the library.

<a id="type-1"> ***<big>Type 1</big>*** </a>

**Run pipeline `scsmop.sh`**

```
    (ScSmOP) :~/SHG023$ ~/ScSmOP/scsmop.sh scsmop.sh -t scrna_10x_v3 -n SHG023 -1 SHG203_S1_L004_R1_001.fastq.gz -2 SHG203_S1_L004_R2_001.fastq.gz -r ~/ScSmOP/RefGenome/refdata-gex-GRCh38-2020-A-STAR/ -@ 10 -w ~/ScSmOP/BarcodeBucket/737K-arc-v1-scrna.txt
```

**Check finish**

```
    (ScSmOP) :~/SHG023$ ls 
    01.BarcodeIden
    BarcodeIdentification.done 
    02.ReadAlign
    SequenceAlignment.done
    04.QualityAssess
    QualityAssessment.done
```

**Get statistic**

```
    (ScSmOP) :~/SHG023$ cd 04.QualityAssess
    (ScSmOP) :~/SHG023/04.QualityAssess$ cat PBMC_5k_final_stat.tsv
    Total_read_pairs 69086417
    Read_pairs_with_full_barcodes 60926690
    Fully_barcode_rate 0.881891
    Cell_count_at_fastq  341342
    Cell_count_estimated 4,712
    Total_gene_detected 9,280
    Mean_gene_per_cell 3
    Median_UMI_per_cell 3
```

<a id="type-2"> <big>***Type 2***</big> </a>

**Edit configuration file**

```
    (ScSmOP) :~/SHG023$ cp ~/Work/ScSmOP/ConfigFiles/OriginalConfigFile.json .
    (ScSmOP) :~/SHG023$ ln -s ScSmOP/BarcodeBucket/737K-arc-v1-scrna.txt .
    (ScSmOP) :~/SHG023$ vi OriginalConfigFile.json
```

**Modifying *OriginalConfigFile.json***

```
    {
        "barcode chain" : [ {"B1-UMI-GENOMEA|1": "R1:1"}, {"GENOMEA|2": "R2:1"}],
        "identifier" : [ {"CELL":"B1"} ],
        "barcode type" :
        {
            "GENOMEA|1":
            {
                "LENGTH": 88,
                # skip polyT
                "SPACE": 34
            }
            ,
            "GENOMEA|2":
            {
                "LENGTH":150,
                "SPACE":0
            }
            ,
            "B1":
            {
                "DENSE": 1,
                "SPACE":0,
                "LAXITY":0,
                "LENGTH":16,
                "MISMATCH":1,
                "WHITE LIST":"737K-arc-v1-scrna.txt"
            },
            "UMI":
            {
                "SPACE": 0,
                "LAXITY": 0,
                "LENGTH": "12",
                "MISMATCH": 0,
                # set to "" tell BARP this is a UMI.
                "WHITE LIST":""
            }
        }
    }
```

*Press `Esc` -> `shift` + `:` -> `wq` -> `enter` in your keyboard to exit the edition.*

**Generate custom configuration file**

```
    (ScSmOP) :~/SHG023$ ~/ScSmOP/Tools/python3 ~/ScSmOP/PythonScript/GenerateConfigFile.py -i OriginalConfigFile.json -o SHG023
    (ScSmOP) :~/SHG023$ ls
    OriginalConfigFile.json
    737K-arc-v1-scrna.txt
    SHG023_config.json
    SHG203_S1_L004_R1_001.fastq.gz
    SHG203_S1_L004_R2_001.fastq.gz
    SHG203_S1_L004_I1_001.fastq.gz
    SHG203_S1_L004_I2_001.fastq.gz
```

**Run `scsmop.sh` with custom configuration file**

This is still a scRNA-seq library require UMI deduplication and gene annotation, set `-t` to "scrna_10x_v3", set `-c` to .

```
    (ScSmOP) :~/SHG023$ ~/ScSmOP/scsmop.sh scsmop.sh -t scrna_10x_v3 -n SHG023 -1 SHG203_S1_L004_R1_001.fastq.gz -2 SHG203_S1_L004_R2_001.fastq.gz -r ~/ScSmOP/RefGenome/refdata-gex-GRCh38-2020-A-STAR/ -@ 10 -c SHG023_config.json
```

**Check finish**

```
    (ScSmOP) :~/SHG023$ ls 
    01.BarcodeIden
    BarcodeIdentification.done 
    02.ReadAlign
    SequenceAlignment.done
    04.QualityAssess
    QualityAssessment.done
```

**Get statistic**

```
    (ScSmOP) :~/SHG023$ cd 04.QualityAssess
    (ScSmOP) :~/SHG023/04.QualityAssess$ cat PBMC_5k_final_stat.tsv
    Total_read_pairs 69086417
    Read_pairs_with_full_barcodes 60926690
    Fully_barcode_rate 0.881891
    Cell_count_at_fastq  341342
    Cell_count_estimated 4,712
    Total_gene_detected 9,280
    Mean_gene_per_cell 3
    Median_UMI_per_cell 3
```

### More complicated DIY

Refer to the paper method.
