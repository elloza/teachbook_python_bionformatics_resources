# RNA-seq · airway

**ES** · [airway_counts.tsv](airway_counts.tsv) contiene los recuentos de 63.677 genes en ocho muestras de músculo liso de las vías respiratorias humanas. Cada línea celular tiene una muestra de control y otra tratada con dexametasona. Las columnas conservan el orden del paquete original.

**EN** · [airway_counts.tsv](airway_counts.tsv) contains counts for 63,677 genes across eight human airway smooth muscle samples. Each cell line has a control and a dexamethasone-treated sample. The columns follow the order of the original package.

| Línea celular / Cell line | Control | Dexametasona / Dexamethasone |
|---|---|---|
| N61311 | SRR1039508 | SRR1039509 |
| N052611 | SRR1039512 | SRR1039513 |
| N080611 | SRR1039516 | SRR1039517 |
| N061011 | SRR1039520 | SRR1039521 |

## Procedencia / Source

- Himes et al. (2014). [PLOS ONE 9, e99625](https://doi.org/10.1371/journal.pone.0099625) · [GEO GSE52778](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE52778)
- Michael Love. [airway 1.22.0, Bioconductor 3.18](https://bioconductor.org/packages/3.18/data/experiment/html/airway.html) · LGPL.
- Exportación de la matriz de recuentos sin filtrar ni normalizar / Export of the unfiltered, unnormalised count matrix.

```r
library(airway)
library(SummarizedExperiment)
data(airway)
x <- assay(airway, "counts")
write.table(data.frame(gene_id = rownames(x), x, check.names = FALSE),
            "airway_counts.tsv", sep = "\t", quote = FALSE, row.names = FALSE)
```
