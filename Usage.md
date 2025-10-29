## `length`
### Usage
```
usage: censtats length [-h] [-i INPUT_STV] [-r INPUT_RM] [-o OUTPUT] [-s OUTPUT_STRAND] [-mu BP_MERGE_UNITS] [-mb BP_MERGE_BLKS] [-ub MIN_BLK_HOR_UNITS] [-ua MIN_ARR_HOR_UNITS] [-fp MIN_ARR_PROP] [-fl MIN_ARR_LEN]

Estimate HOR array length from stv bed file / HumAS-HMMER output.

options:
  -h, --help            show this help message and exit
  -i, --input_stv INPUT_STV
                        Input stv row bed file produced by HumAS-HMMER and stv. Expects columns: ['chrom', 'chrom_st', 'chrom_end', 'name', 'score', 'strand']
  -r, --input_rm INPUT_RM
                        Input tab-delimited RepeatMasker file with no header. Prevents joining across. Expects columns: ['contig', 'start', 'end', 'type', 'rClass'] at indices [4, 5, 6, 9, 10].
  -o, --output OUTPUT   Output bed file with columns: ['chrom', 'chrom_st', 'chrom_end', 'name', 'score', 'prop']
  -s, --output_strand OUTPUT_STRAND
                        Output bed file with columns: ['chrom', 'chrom_st', 'chrom_end', 'name', 'score', 'prop']
  -mu, --bp_merge_units BP_MERGE_UNITS
                        Merge HOR units into HOR blocks within this number of base pairs.
  -mb, --bp_merge_blks BP_MERGE_BLKS
                        Merge HOR blocks into HOR arrays within this number of bases pairs.
  -ub, --min_blk_hor_units MIN_BLK_HOR_UNITS
                        HOR blocks must have at least n HOR units unbroken.
  -ua, --min_arr_hor_units MIN_ARR_HOR_UNITS
                        Require that an HOR array have at least n HOR units.
  -fp, --min_arr_prop MIN_ARR_PROP
                        Require that an HOR array is greater than .
  -fl, --min_arr_len MIN_ARR_LEN
                        Require that an HOR array is this size in bp.
```

```bash
censtats length -i stv_row.bed > hor_len.bed
```

### Input
1. Structural variant (StV) bed files from [`stv`](https://github.com/fedorrik/stv).

```
chr10:38500001-42550000	39631089	39631260	S1C10H1L.1	0	+	39631089	39631260	0,0,0
chr10:38500001-42550000	39631770	39631939	S1C10H1L.5	0	+	39631770	39631939	0,0,0
chr10:38500001-42550000	39633797	39635153	S1C10H1L.5_2-3_5_7-8	0	+	39633797	39635153	0,0,0
```

### Output
* Coordinates of live HOR arrays per chromosome and their length.
* Format `['chrom', 'chrom_st', 'chrom_end', 'name', 'score', 'prop']`
    * `name` - length of HOR array
    * `score` - Number of HORs merged.
    * `prop` - Proportion of merged HOR array that contains HOR units.

```
chm13_chr1:121119216-127324115  121796161       126300487       4504326 9458    0.9976622473595383
chm13_chr2:91797405-95195171    92316506        94672685        2356179 4578    0.990176892332883
chm13_chr3:89839389-96998088    91735126        92595837        860711  343     0.9994051429573922
chm13_chr3:89839389-96998088    92869620        92903114        33494   13      0.9996417268764555
chm13_chr3:89839389-96998088    95863532        96414947        551415  260     0.9995302993208383
```

## `non-redundant`
### Usage
```
usage: censtats nonredundant [-h] -l INFILE_LEFT -r INFILE_RIGHT [-ol OUTFILE_LEFT] [-or OUTFILE_RIGHT] [-b OUTFILE_BOTH] [-dl DUPLICATES_LEFT] [-dr DUPLICATES_RIGHT] [-d DIFF_BP]

Get non-redundant list of centromeres based on HOR array length from two AS-HOR array length lists.

options:
  -h, --help            show this help message and exit
  -l, --infile_left INFILE_LEFT
                        Centromere lengths. Expects columns: ['ctg', 'start', 'end', 'length']. The 'ctg' column must be able to be split by '_' into ['sample', 'chr', 'hap-ctg']. ex. 'HG01573_rc-
                        chr1_haplotype1-0000024:121168122-126852171'
  -r, --infile_right INFILE_RIGHT
                        Centromere lengths. Same format expected as --infile_left.
  -ol, --outfile_left OUTFILE_LEFT
                        Unique centromeres from --infile_left.
  -or, --outfile_right OUTFILE_RIGHT
                        Unique centromeres from --infile_right.
  -b, --outfile_both OUTFILE_BOTH
                        Centromeres shared by both files. Centromeres from --infile_left in first four columns and centromeres from --infile_right in last four columns.
  -dl, --duplicates_left DUPLICATES_LEFT
                        Potentially duplicated centromeres from --infile_left.
  -dr, --duplicates_right DUPLICATES_RIGHT
                        Potentially duplicated centromeres from --infile_right.
  -d, --diff_bp DIFF_BP
                        Difference in base pair length between two HOR arrays to be considered different. Defaults to 1000 bp
```
### Input
1. HOR array length file produced by `censtats length`.
2. Comparison HOR array length file produced by `censtats length`.

### Output
1. HOR arrays that are unique to left and right files
2. HOR arrays that are in both left and right inputs
```
HG02106_chr4_haplotype2-0000084:49309007-53526905	49808988	53004218	1858740	HG02106_chr4_h1tg000019l#1-178631157:36688421-40906281	37188396	40383626	1858740
HG03065_rc-chr4_haplotype1-0000025:49478455-53359703	49978454	52828823	2383034	HG03065_chr4_h1tg000047l#1-39659155:3348191-7229389	3848176	6698545	2383034
```
3. Potentially duplicated HOR arrays.
    * This is determined based on identical lengths.

## `entropy`
### Usage
```
usage: censtats entropy [-h] -i INPUT [-w WINDOW] -o OUTDIR [--ignore_repeats [IGNORE_REPEATS ...]] [--omit_plot]

Calculate shannon index across a region from RepeatMasker repeats.

options:
  -h, --help            show this help message and exit
  -i, --input INPUT     Repeatmasker bedfile. Expects ('chrom', 'chromStart', 'chromEnd', 'name', 'score', 'strand', 'thickStart', 'thickEnd', 'itemRgb'). The 'name' column should correspond to the
                        repeat name.
  -w, --window WINDOW   Window size. Default: 100000
  -o, --outdir OUTDIR   Output dir. Will produce a BED9 file where 'score' corresponds to the Shannon index. The plot visualize this index across the given repeat region.
  --ignore_repeats [IGNORE_REPEATS ...]
                        Repeat types to ignore in calculation. Default: {'Simple_repeat', 'SAR'}
  --omit_plot           Omit plot.
```

### Input
RepeatMasker BED9 file.
* Requires at the minimum the columns: `[chrom, chromStart, chromEnd, name]`
```
haplotype1-0000001	80	1668	(GAATG)n
haplotype1-0000001	1671	1709	SVA_A
```
* The `rgb` column will color the resulting region in the output plot.
```
haplotype1-0000001	80	1668	(GAATG)n	0	+	80	1668	255,0,0
haplotype1-0000001	1671	1709	SVA_A	0	-	1671	1709	255,0,0
```

### Output
1. BED9 file with Shannon index in the `score` column.
    * The `rgb` column scales with the index value ranging red to orange to green.
```
haplotype1-0000001	80	100080	shannon_index	0.417	+	80	100080	255,137,0
haplotype1-0000001	100080	200080	shannon_index	0.379	+	100080	200080	255,126,0
```
2. Shannon index plot.
    * Black regions are regions with non-zero Shannon index
    * Can be omitted with `--omit-plot`
![haplotype1-0000001](https://github.com/user-attachments/assets/02a068d2-a586-4626-b513-75cd9f53c68d)


## `self-ident`
### Usage
```
usage: censtats self-ident [-h] -i INFILE -o OUTDIR [-x {1D,2D}] [-p PROCESSES] [-t IDENT_THR] [-w WINDOW] [-k KMER_SIZE] [-d DELTA] [-m MODIMIZER] [-b N_BINS] [--ignore_bands IGNORE_BANDS]
                           [--round_ndigits ROUND_NDIGITS]

Approximate 1D or 2D average self nucleotide identity via a k-mer-based containment index. Uses ModDotPlot's library.

options:
  -h, --help            show this help message and exit
  -i, --infile INFILE   Input fasta.
  -o, --outdir OUTDIR   Output directory for self-identity alignment bedfile by contig.
  -x, --dim {1D,2D}     Dimensionality of self-identity returned.
  -p, --processes PROCESSES
                        Number of processes.
  -t, --ident_thr IDENT_THR
                        Identity threshold.
  -w, --window WINDOW   Window size.
  -k, --kmer_size KMER_SIZE
                        K-mer size.
  -d, --delta DELTA     Fraction of neighboring partition to include in identity estimation. Must be between 0 and 1, use > 0.5 is not recommended.
  -m, --modimizer MODIMIZER
                        Modimizer sketch size. A lower value will reduce the number of modimizers, but will increase performance. Must be less than --window.
  -b, --n_bins N_BINS   Number of bins to calculate average sequence identity over. Only applicable if mode is 1D.
  --ignore_bands IGNORE_BANDS
                        Number of bands ignored along self-identity diagonal. Only applicable if mode is 1D.
  --round_ndigits ROUND_NDIGITS
                        Round identity to specified ndigits.
```
* Parameters are identical to ModDotPlot's [documentation](https://github.com/marbl/ModDotPlot?tab=readme-ov-file#standard-arguments).

### Input
* Fasta file. Single or multiple sequences are supported.

### Output
* 1D self-identity
```
chr1:121119252-127324151	1	5000	83.33
chr1:121119252-127324151	5001	10000	83.406
```
* 2D self-identity
```
chr1:121119252-127324151	1	5000	chr1:121119252-127324151	1	5000	100.0
chr1:121119252-127324151	1	5000	chr1:121119252-127324151	5001	10000	96.851
```

## `kmer-entropy`
### Usage
```
usage: censtats kmer-entropy [-h] -i INPUT [-w WINDOW] [-k KMER_SIZE] -o OUTDIR [-c CORES] [--omit_plot]

Calculate shannon index across a region from kmers.

options:
  -h, --help            show this help message and exit
  -i INPUT, --input INPUT
                        Fasta file of region to evaluate.
  -w WINDOW, --window WINDOW
                        Window size. Default: 100000
  -k KMER_SIZE, --kmer-size KMER_SIZE
                        Kmer size. Default: 100
  -o OUTDIR, --outdir OUTDIR
                        Output dir. Will produce a BED9 file where 'score' corresponds to the Shannon index. The
                        plot visualizes this value across the given repeat region.
  -c CORES, --cores CORES
                        Number of cores to use.
  --omit_plot           Omit plot.
```

### Input
Fasta file.

### Output
1. BED9 file with Shannon index in the `score` column.
    * The `rgb` column scales with the index value ranging red to orange to green.
```
haplotype1-0000001	80	100080	shannon_index	0.417	+	80	100080	255,137,0
haplotype1-0000001	100080	200080	shannon_index	0.379	+	100080	200080	255,126,0
```
2. Shannon index plot.
    * Can be omitted with `--omit-plot`
