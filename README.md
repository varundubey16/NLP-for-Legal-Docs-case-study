# NLP for Indian Legal Docs

NLP pipeline for Indian legal documents. One file in, structured output out.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/11Qsr4r4HBYi1cqOsi5QoE2k549EnWSht?usp=sharing)

## Output
- document type + jurisdiction
- citations (AIR, SCR, SCC), statutes, sections, case names, dates, rupee amounts
- named entities
- role label per passage (facts, reasoning, holding, duties, liability...)
- extractive summary, page number on every line
- semantic search over the document

## Run
1. Colab, GPU runtime (T4)
2. Cell 1: installs
3. upload your file, set `upldedfile='yourfile.pdf'` in Cell 2, run it

Demo file: `scjudgement1963.pdf` - *Fateh Chand v. Balkishan Dass*, AIR 1963 SC 1405. Public record, Supreme Court of India.

## Formats
PDF (scanned pages go through Tesseract OCR), DOCX, HTML, TXT, MD, CSV, TSV, JSON, XML, YAML, XLSX, PPTX, RTF, ODT, EPUB, EML

## How it works
- rules first for document type, zero-shot DeBERTa-v3 only when rules are unclear
- zero-shot DeBERTa-v3 for jurisdiction and passage roles
- BERT NER for entities, MiniLM for search
- regex for references
- summary is extractive, nothing generated. an abstractive model invented a court and an Act, so it was dropped

## Results
10-document test set (judgments, Acts, government contracts). Type 6/6 and jurisdiction 6/6 on the documents run so far. Full table and failures in [CASESTUDY.md](CASESTUDY.md).

## Files
- `indlegalnlp.ipynb` - the pipeline
- `scjudgement1963.pdf` - demo document
- `CASESTUDY.md` - benchmark, findings, what broke - REMOVED - WILL POLISH & UPDATE for future work

## Scope
Indian legal documents, English only. Review aid, no legal advice xd... -_-