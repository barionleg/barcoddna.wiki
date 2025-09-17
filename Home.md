[Welcome to the barcoddna wiki!](https://github.com/barionleg/barcoddna/wiki/Home/)

<html>
<body>
<!--StartFragment-->

AAACACG | 0.42857142857142855 | 7 | 2 | 4 | 0.3 | 0.7 -- | -- | -- | -- | -- | -- | --


<!--EndFragment-->
</body>
</html>



<img width="297" height="110" alt="image" src="https://github.com/user-attachments/assets/c5079765-930f-4dad-a328-86b4a4443deb" />


# barcod's dna

Generate DNA barcode sets with guaranteed minimum edit distance between any two barcodes. 
Levenshtein string distance is used, so errors can be detected and/or corrected when the barcode is embedded in a known sequence context, such as a barcoded primer or vector.
Similar to [DNABarcodes](https://www.bioconductor.org/packages/release/bioc/html/DNABarcodes.html), but may yield larger barcode sets in less time. 

## Install
Requires python 3.6 or higher. The example below uses conda, available [here](https://docs.conda.io/en/latest/miniconda.html).

```
conda create -n dnabarcodes python=3.6
conda activate dnabarcodes
conda install -y --file requirements.txt
```
## Run

```
python barcode_design.py -h
python barcode_design.py
```

<img src="example.png" width="500">

