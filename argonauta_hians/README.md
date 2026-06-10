# Argonauta hians (Аргонавт)

NCBI accession: [GCA_054771915.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_054771915.1/)

## Описание организма
TODO: среда обитания, температура, основные признаки

## Параметры сборки

| Параметр | Значение |
|---|---|
| Длина генома (scaffolds >1 Mb) | 1,595,110,620 bp |
| Число скаффолдов | 130 |
| N50 (scaffold) | 30,661,994 bp |
| GC% | 39.19 |
| Число генов | 13,848 |
| Статей в PubMed | TODO |

## Таблица 1. Распределение вторичных структур по регионам

| Участок | G4 (n) | G4 (%) | Zhunt (n) | Zhunt (%) | ZDNABERT (n) | ZDNABERT (%) |
|---|---|---|---|---|---|---|
| Exons | 436 | 0.84 | 3313 | 0.36 | 9 | 0.30 |
| Introns | 13142 | 25.27 | 253682 | 27.41 | 807 | 27.15 |
| Promoters (1000 bp up) | 395 | 0.76 | 7896 | 0.85 | 22 | 0.74 |
| Downstream (200 bp) | 236 | 0.45 | 2287 | 0.25 | 1 | 0.03 |
| Intergenic | 33430 | 64.29 | 660502 | 71.36 | 2133 | 71.77 |
| **Всего** | **52000** | | **925600** | | **2972** | |

## Таблица 2. Доля регионов с хотя бы одной структурой

| Участок | Всего регионов | % с G4 | % с Zhunt | % с ZDNABERT |
|---|---|---|---|---|
| Exons | 125757 | 0.29 | 2.26 | 0.01 |
| Introns | 112204 | 6.00 | 33.49 | 0.32 |
| Promoters (1000 bp up) | 13848 | 2.19 | 29.21 | 0.15 |
| Downstream (200 bp) | 13848 | 1.49 | 11.66 | 0.01 |
| Intergenic | 13023 | 40.82 | 71.84 | 1.39 |

## Сравнение с фоном

Фон = доля длины региона в геноме. Обогащение = (% структур в регионе) / (% длины региона в геноме).

| Участок | Длина (фон, %) | G4 (%) | Zhunt (%) | ZDNABERT (%) | G4 enrich | Zhunt enrich | ZDNABERT enrich |
|---|---|---|---|---|---|---|---|
| Exons | 1.53 | 0.84 | 0.36 | 0.30 | 0.55× | 0.23× | 0.20× |
| Introns | 25.19 | 25.27 | 27.41 | 27.15 | 1.00× | 1.09× | 1.08× |
| Promoters (1000 bp up) | 0.87 | 0.76 | 0.85 | 0.74 | 0.88× | 0.98× | 0.85× |
| Downstream (200 bp) | 0.17 | 0.45 | 0.25 | 0.03 | 2.61× | 1.42× | 0.19× |
| Intergenic | 72.32 | 64.29 | 71.36 | 71.77 | 0.89× | 0.99× | 0.99× |

Обогащение >1 = регион обогащён структурой относительно фона; <1 = обеднён.

## Эпигенетические гены (HMMER + Pfam)

Проверено 10 семейств. Всего хитов: 291.

| Семейство | Pfam ID | Уник. генов | Лучший ген (E-value) |
|---|---|---|---|
| DNA_methylase | PF00145 | 4 | gene-Ahia01_000371600 (1.4e-47) |
| Histone | PF00125 | 74 | gene-Ahia01_000583900 (2.8e-39) |
| SET | PF00856 | 37 | gene-Ahia01_000597200 (1.3e-29) |
| Acetyltransf_1 | PF00583 | 24 | gene-Ahia01_000050000 (2.5e-20) |
| PWWP | PF00855 | 13 | gene-Ahia01_000871400 (2.0e-35) |
| Ependymin | PF00811 | 3 | gene-Ahia01_001288000 (2.7e-14) |
| Bromodomain | PF00439 | 23 | gene-Ahia01_000536200 (9.7e-110) |
| — | PF01361 | 0 | не найдено |
| SMC_N | PF02463 | 46 | gene-Ahia01_000157800 (1.4e-58) |
| PHD | PF00628 | 67 | gene-Ahia01_001079200 (2.6e-22) |

Полные результаты — `data/argonauta_hians_epigenetics.txt`.

## Файлы
- `data/argonauta_hians_g4.bed` — G-квадруплексы
- `data/argonauta_hians_zhunt.bed.gz` — Zhunt z-score >400 (сжато)
- `data/argonauta_hians_zhunt_merged.bed` — Zhunt после merge
- `data/argonauta_hians_zdnabert.bed` — ZDNABERT (threshold 0.5)
- `data/argonauta_hians_zdnabert_merged.bed` — ZDNABERT после merge
- `data/argonauta_hians_epigenetics.txt` — hmmsearch
- `data/argonauta_hians_proteins.fasta.gz` — протеом
- `data/argonauta_hians_<region>.bed` — gene/exon/intron/promoter/downstream/intergenic

## Использованные команды
См. `/scripts/` в корне репозитория.