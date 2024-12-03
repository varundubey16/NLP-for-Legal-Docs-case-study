# NLP use case study for INDIAN Legal documents - Case study - start - 23/10/2024

0 hallucination NLP pipeline for Indian legal documents. Extract citations (AIR/SCR/SCC), sections, entities, rhetorical roles & page grounded extractive summaries from 15+ file formats. One file in, structured output out.

[![Colab link to file](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/11Qsr4r4HBYi1cqOsi5QoE2k549EnWSht?usp=sharing)

## Output
- document type + the jurisdiction
- citations ALL (AIR/SCR/SCC) + statutes, sections, case names, dates, rupee amounts etc
- named entities
- role label per passage (facts/reasoning/holding/duties/liability...)
- extractive summary, page no. on every line
- semantic search over the whole doc

## run method
1. Colab - set CPU to GPU runtime (T4), needed for models, CPU extremely slow.
2. Cell 1 to install pips, 2 to run the engine.
3. file used for case study (added in repo) `scjudgement1963.pdf` - *Fateh Chand v. Balkishan Dass*, AIR 1963 SC 1405. Public record-SCI

## Formats
PDF (scanned pages through Tesseract OCR) (DOCX, HTML, TXT, MD, CSV, TSV, JSON, XML, YAML, XLSX, PPTX, RTF, ODT, EPUB, EML etc)

## System design
- rules first for doc type, zero-shot DeBERTa-v3 ONLY when rules are unclear
- zero-shot DeBERTa-v3 for jurisdiction + passage roles
- BERT NER for entities + MiniLM for search
- regex for references (refrs)
- summary = extractive, nothing generated. (abstractive models invented court +Acts,  so was dropped on Nov 24)

## Final results
10 document test set (judgments, Acts, government contracts). Type 6/6 & jurisdiction 6/6 on the documents run so far. Full table and failures in [casestudy.md](casestudy.md).

## Files
- `.ipynb` - the pipeline
- `scjudgement1963.pdf` - used for case study (document)
- `casestudy.md` - benchmarks+findings+list of what broke - REMOVED - WILL POLISH & UPDATE for future work

## Scope on
Indian legal documents, Eng only. Review aid, no legal advice...