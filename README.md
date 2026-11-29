# Reproducing-Making-Science-Simple
We reproduce results from the paper "Making Science Simple: Corpora for the Lay Summarisation of Scientific Literature", published in EMNLP 2022 ([https://doi.org/10.18653/v1/2022.emnlp-main.724](https://doi.org/10.18653/v1/2022.emnlp-main.724)).

Specifically, we reproduce table 2, figure 3 and figure 4. These results compare the PLOS and eLife datasets in terms of readability of abstracts and summaries (table 2), overlap between words and POS-classes between abstracts and summaries (figure 3) and abstractiveness of vocabulary between the two summary datasets (figure 4).

## Data and usage
Data is linked to on the [Corpora-for-Lay-Summarisation Repository](https://github.com/TGoldsack1/Corpora_for_Lay_Summarisation/tree/main) and includes the PLOS and eLife datasets.

Extract the dataset folders into a 'data' folder ('main/data/plos' and 'main/data/elife') to use the project code.

Run the notebooks 'Table_2.ipynb', 'Figure_3.ipynb' and 'Figure_4.ipynb' to reproduce our results. Figure 3 takes longer to produce since POS-tagging is slow, but it can optionally be made from a sample of the data.

## Reproduction of figures

Our reproduction supports the authors’ findings about readability, content
word patterns and abstractiveness in the PLOS and eLife datasets. See details in our [reproducibility report](https://drive.google.com/file/d/1VsrFJjTvMdzSKmPXB5cRXwHHG5E7zyUM/view?usp=sharing). Side-by-side views of original and reproduced figures are shown below.

### Table 2
<img src="findings/side-by-side/Table_2.png" alt="Table 2" style="width: 8000px;"/>

### Figure 3
<img src="findings/side-by-side/Figure_3.png" alt="Figure 3" style="width: 8000px;"/>

### Figure 4
<img src="findings/side-by-side/Figure_4.png" alt="Figure 4" style="width: 8000px;"/>



