# Judge — DART disclosure XML parser

A Colab notebook that parses Korean corporate disclosure XML files (DART) and pulls out the report date,
the *business overview* section, and the *management opinion* section into one table (`회사명, 날짜, 사업개요, 경영의견`).

It built the text corpus for **Team Octopus**'s ESG classification project at the Samjong KPMG ESG competition (2023, finalist).
Only the parsing code is shared here; the disclosure files and the resulting corpus are not.

- `xml뽑기.ipynb` — regex + BeautifulSoup section extraction and the CSV export
