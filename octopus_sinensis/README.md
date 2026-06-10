# Octopus sinensis (Восточноазиатский обыкновенный осьминог)

NCBI accession: [GCF_006345805.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_006345805.1/)

## Описание организма
TODO: среда обитания, температура, основные признаки

## Параметры сборки

| Параметр | Значение |
|---|---|
| Длина генома (scaffolds >1 Mb) | 2,343,179,284 bp |
| Число скаффолдов | 32 |
| N50 (scaffold) | 109,703,381 bp |
| GC% | 36.32 |
| Число генов | 23,252 |
| Статей в PubMed | TODO |

## Таблица 1. Распределение вторичных структур по регионам

| Участок | G4 (n) | G4 (%) | Zhunt (n) | Zhunt (%) | ZDNABERT (n) | ZDNABERT (%) |
|---|---|---|---|---|---|---|
| Exons | 324 | 0.86 | 28462 | 1.70 | 13 | 0.47 |
| Introns | 13811 | 36.63 | 657566 | 39.22 | 577 | 20.91 |
| Promoters (1000 bp up) | 561 | 1.49 | 15144 | 0.90 | 28 | 1.01 |
| Downstream (200 bp) | 58 | 0.15 | 3341 | 0.20 | 1 | 0.04 |
| Intergenic | 16554 | 43.90 | 983770 | 58.67 | 2147 | 77.82 |
| **Всего** | **37708** | | **1676718** | | **2759** | |

## Таблица 2. Доля регионов с хотя бы одной структурой

| Участок | Всего регионов | % с G4 | % с Zhunt | % с ZDNABERT |
|---|---|---|---|---|
| Exons | 167266 | 0.18 | 11.21 | 0.01 |
| Introns | 158662 | 6.12 | 51.89 | 0.13 |
| Promoters (1000 bp up) | 23252 | 2.30 | 36.09 | 0.09 |
| Downstream (200 bp) | 23252 | 0.25 | 11.70 | 0.00 |
| Intergenic | 16941 | 33.35 | 73.28 | 0.66 |

## Сравнение с фоном

Фон = доля длины региона в геноме. Обогащение = (% структур в регионе) / (% длины региона в геноме).

| Участок | Длина (фон, %) | G4 (%) | Zhunt (%) | ZDNABERT (%) | G4 enrich | Zhunt enrich | ZDNABERT enrich |
|---|---|---|---|---|---|---|---|
| Exons | 1.89 | 0.86 | 1.70 | 0.47 | 0.46× | 0.90× | 0.25× |
| Introns | 43.95 | 36.63 | 39.22 | 20.91 | 0.83× | 0.89× | 0.48× |
| Promoters (1000 bp up) | 0.99 | 1.49 | 0.90 | 1.01 | 1.50× | 0.91× | 1.02× |
| Downstream (200 bp) | 0.20 | 0.15 | 0.20 | 0.04 | 0.78× | 1.00× | 0.18× |
| Intergenic | 55.15 | 43.90 | 58.67 | 77.82 | 0.80× | 1.06× | 1.41× |

Обогащение >1 = регион обогащён структурой относительно фона; <1 = обеднён.

## Эпигенетические гены (HMMER + Pfam)

Проверено 10 семейств. Всего хитов: 818.

| Семейство | Pfam ID | Уник. генов | Лучший ген (E-value) |
|---|---|---|---|
| DNA_methylase | PF00145 | 16 | rna-XM_029793905.2 (7.7e-49) |
| Histone | PF00125 | 191 | rna-XM_029784555.2 (2.9e-99) |
| SET | PF00856 | 77 | rna-XM_029791459.2 (1.5e-28) |
| Acetyltransf_1 | PF00583 | 49 | rna-XM_029778894.2 (6.4e-20) |
| PWWP | PF00855 | 46 | rna-XM_036509698.1 (3.4e-34) |
| Ependymin | PF00811 | 3 | rna-XM_029801344.2 (4.4e-14) |
| Bromodomain | PF00439 | 84 | rna-XM_036514796.1 (4.5e-61) |
| Tautomerase | PF01361 | 2 | rna-XM_029791781.2 (9.8e-02) |
| SMC_N | PF02463 | 74 | rna-XM_029780832.2 (1.2e-59) |
| PHD | PF00628 | 276 | rna-XM_036500999.1 (2.5e-35) |

Полные результаты — `data/octopus_sinensis_epigenetics.txt`.

## Файлы
- `data/octopus_sinensis_g4.bed` — G-квадруплексы
- `data/octopus_sinensis_zhunt.bed.gz` — Zhunt z-score >400 (сжато)
- `data/octopus_sinensis_zhunt_merged.bed` — Zhunt после merge
- `data/octopus_sinensis_zdnabert.bed` — ZDNABERT (threshold 0.5)
- `data/octopus_sinensis_zdnabert_merged.bed` — ZDNABERT после merge
- `data/octopus_sinensis_epigenetics.txt` — hmmsearch
- `data/octopus_sinensis_proteins.fasta.gz` — протеом
- `data/octopus_sinensis_<region>.bed` — gene/exon/intron/promoter/downstream/intergenic

## Использованные команды
См. `/scripts/` в корне репозитория.