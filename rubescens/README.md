# Octopus rubescens (Красный осьминог)

NCBI accession: [TODO_GCA](https://www.ncbi.nlm.nih.gov/datasets/genome/TODO_GCA/)

## Описание организма
TODO: среда обитания, температура, основные признаки

## Параметры сборки

| Параметр | Значение |
|---|---|
| Длина генома (scaffolds >1 Mb) | 1,503,323,558 bp |
| Число скаффолдов | 30 |
| N50 (scaffold) | 75,972,643 bp |
| GC% | 36.09 |
| Число генов | 39,420 |
| Статей в PubMed | TODO |

## Таблица 1. Распределение вторичных структур по регионам

| Участок | G4 (n) | G4 (%) | Zhunt (n) | Zhunt (%) | ZDNABERT (n) | ZDNABERT (%) |
|---|---|---|---|---|---|---|
| Exons | 264 | 2.36 | 16012 | 2.53 | 196 | 7.19 |
| Introns | 2828 | 25.31 | 124980 | 19.76 | 624 | 22.90 |
| Promoters (1000 bp up) | 501 | 4.48 | 16994 | 2.69 | 204 | 7.49 |
| Downstream (200 bp) | 138 | 1.24 | 3961 | 0.63 | 58 | 2.13 |
| Intergenic | 7587 | 67.90 | 478734 | 75.68 | 1716 | 62.97 |
| **Всего** | **11173** | | **632564** | | **2725** | |

## Таблица 2. Доля регионов с хотя бы одной структурой

| Участок | Всего регионов | % с G4 | % с Zhunt | % с ZDNABERT |
|---|---|---|---|---|
| Exons | 155215 | 0.12 | 7.86 | 0.11 |
| Introns | 115795 | 2.26 | 35.62 | 0.44 |
| Promoters (1000 bp up) | 39420 | 1.16 | 26.95 | 0.45 |
| Downstream (200 bp) | 39420 | 0.33 | 8.45 | 0.14 |
| Intergenic | 34950 | 15.54 | 58.99 | 2.51 |

## Сравнение с фоном

Фон = доля длины региона в геноме. Обогащение = (% структур в регионе) / (% длины региона в геноме).

| Участок | Длина (фон, %) | G4 (%) | Zhunt (%) | ZDNABERT (%) | G4 enrich | Zhunt enrich | ZDNABERT enrich |
|---|---|---|---|---|---|---|---|
| Exons | 2.03 | 2.36 | 2.53 | 7.19 | 1.17× | 1.25× | 3.55× |
| Introns | 19.18 | 25.31 | 19.76 | 22.90 | 1.32× | 1.03× | 1.19× |
| Promoters (1000 bp up) | 2.62 | 4.48 | 2.69 | 7.49 | 1.71× | 1.02× | 2.86× |
| Downstream (200 bp) | 0.52 | 1.24 | 0.63 | 2.13 | 2.36× | 1.19× | 4.06× |
| Intergenic | 75.90 | 67.90 | 75.68 | 62.97 | 0.89× | 1.00× | 0.83× |

Обогащение >1 = регион обогащён структурой относительно фона; <1 = обеднён.

## Эпигенетические гены (HMMER + Pfam)

Проверено 10 семейств. Всего хитов: 247.

| Семейство | Pfam ID | Уник. генов | Лучший ген (E-value) |
|---|---|---|---|
| DNA_methylase | PF00145 | 4 | 20965_t (3.0e-20) |
| Histone | PF00125 | 31 | 11607_t (7.9e-39) |
| SET | PF00856 | 28 | 14365_t (4.5e-30) |
| Acetyltransf_1 | PF00583 | 11 | 18699_t (1.2e-19) |
| PWWP | PF00855 | 11 | 28819_t (8.7e-17) |
| Ependymin | PF00811 | 2 | 38359_t (2.4e-02) |
| Bromodomain | PF00439 | 22 | 17487_t (1.4e-40) |
| Tautomerase | PF01361 | 2 | 29141_t (3.2e-02) |
| SMC_N | PF02463 | 36 | 38108_t (9.8e-52) |
| PHD | PF00628 | 100 | 24109_t (1.4e-32) |

Полные результаты — `data/rubescens_epigenetics.txt`.

## Файлы
- `data/rubescens_g4.bed` — G-квадруплексы
- `data/rubescens_zhunt.bed.gz` — Zhunt z-score >400 (сжато)
- `data/rubescens_zhunt_merged.bed` — Zhunt после merge
- `data/rubescens_zdnabert.bed` — ZDNABERT (threshold 0.5)
- `data/rubescens_zdnabert_merged.bed` — ZDNABERT после merge
- `data/rubescens_epigenetics.txt` — hmmsearch
- `data/rubescens_proteins.fasta.gz` — протеом
- `data/rubescens_<region>.bed` — gene/exon/intron/promoter/downstream/intergenic

## Использованные команды
См. `/scripts/` в корне репозитория.