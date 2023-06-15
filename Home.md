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
