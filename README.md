# Turkish Handwriting Line Dataset

A line-level dataset of offline Turkish handwriting: **2,723 scanned handwritten text lines from 51 writers**, each paired with its transcription.

The data was collected for the MSc thesis *Offline Handwriting Recognition Using Deep Learning with Emphasis on Data Augmentation Effects* (Fırat Kızılırmak, Sabancı University, July 2022; supervisor Prof. Berrin Yanıkoğlu). To our knowledge it was the first line-level Turkish handwriting dataset.

## Contents

```
img/                      2,723 line images (PNG scans, ~100 px high)
turkish_handwriting.csv   one row per line image
```

| Column | Description |
|---|---|
| `image_path` | Relative path to the line image, e.g. `img/w001_0000.png` |
| `text` | Transcription of the line |
| `writer_id` | Anonymous writer id (`w001` … `w051`) |
| `source` | Where the copied text came from: `bilkent` or `wikipedia` |

```python
import pandas as pd
from PIL import Image

df = pd.read_csv("turkish_handwriting.csv", keep_default_na=False)
row = df.iloc[0]
img = Image.open(row.image_path)
print(row.text)
```

## Statistics

| Source | Lines | Writers |
|---|---|---|
| Bilkent essays | 1,718 | 24 |
| Wikipedia | 1,005 | 29 |
| **Total** | **2,723** | **51** |

- ~20,200 words, ~150,000 characters; 55 characters per line on average.
- Two writers contributed to both sources.
- The character set covers the full Turkish alphabet (ç, ğ, ı, İ, ö, ş, ü), digits and common punctuation.

## Collection

Native Turkish speakers copied text by hand onto A4 pages, which were scanned and segmented into lines with a genetic-algorithm based line segmentation tool. The copied text came from two sources:

- **Bilkent**: student essays from the [Bilkent Turkish Writings Dataset](https://github.com/selimfirat/bilkent-turkish-writings-dataset).
- **Wikipedia**: passages from Turkish Wikipedia articles (e.g. *Timur*, *Evrim*, *Telgraf*, *Abant Gölü*, *1980 Azor Adaları depremi*).

Each transcription is the text written on that line. Where a writer deviated from the source text (skipped, added or misspelled a word), the transcription follows the handwriting. Words split across lines keep the writer's hyphen when one was written. Quotes are normalized to straight `'` and `"`.

Blank crops, crops containing more than one handwritten row, and duplicate scans were removed.

## Recommended use

There is no fixed split in this release. Split **by `writer_id`** so that no writer appears in both training and test data; otherwise results overstate performance on unseen handwriting.

## Licensing and attribution

The line images are original handwriting collected for the thesis. The transcribed text is derived from:

- Turkish Wikipedia articles, licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- The Bilkent Turkish Writings Dataset, which is distributed for academic use (see its [license](https://github.com/selimfirat/bilkent-turkish-writings-dataset/blob/main/LICENSE)).

Please respect both when using this dataset.

## Citation

```bibtex
@mastersthesis{kizilirmak2022offline,
  title  = {Offline Handwriting Recognition Using Deep Learning with Emphasis on Data Augmentation Effects},
  author = {K{\i}z{\i}l{\i}rmak, F{\i}rat},
  school = {Sabanc{\i} University},
  year   = {2022}
}
```

Related paper (English handwriting, IAM): F. Kızılırmak and B. Yanıkoğlu, *CNN-BiLSTM model for English Handwriting Recognition: Comprehensive Evaluation on the IAM Dataset*, arXiv:2307.00664, 2023.
