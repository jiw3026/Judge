# Judge — DART disclosure XML parser

A Colab notebook that parses Korean corporate disclosure XML files (DART) and pulls out the report date,
the *business overview* section, and the *management opinion* section into one table (`회사명, 날짜, 사업개요, 경영의견`).

It built the text corpus for the ESG classification project in [octopus_please_](https://github.com/jiw3026/octopus_please_) (KPMG Ideathon 2023).

- `xml뽑기.ipynb` — regex + BeautifulSoup section extraction and the CSV export
