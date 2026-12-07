# Multimodal Document Forensics

**Data Science Intern — Forensics Team · Ernst & Young · May–July 2024**

Computer vision · Document intelligence · Tampering localization · Investigation automation

## Engineering problem

Financial document forgery detection requires more than a document-level classification: investigators need localized visual evidence, a manageable false-positive rate and reliable information for case review.

## Contributions

- Built a multimodal pipeline combining computer vision, OCR and layout-aware Transformers to detect manipulation in cheques and financial documents.
- Developed pixel-level forgery localization using TruFor and Vision Transformers.
- Designed and deployed an AWS investigation platform combining retrieval-augmented generation, confidence-calibrated predictions and visual evidence.
- Automated case triage through AWS Lambda to reduce investigator review time.

## System overview

```mermaid
flowchart TD
    A[Financial document] --> B[OCR and layout analysis]
    A --> C[Visual forgery localization]
    B --> D[Fraud assessment]
    C --> D
    C --> E[Visual evidence]
    D --> F[Investigation platform]
    E --> F
    G[Retrieval-augmented generation] --> F
    F --> H[Case triage]
```

## Engineering outcomes

| Metric | Result |
| --- | ---: |
| Fraud recall at 2% false-positive rate | 97.8% |
| Tampering localization IoU | 0.87 |
| False-positive investigations | 40% reduction |
| Investigator review time | 65% reduction |

The document-forensics pipeline was adopted by the forensics team.

## Technical focus

Computer vision · OCR · Layout-aware Transformers · TruFor · Vision Transformers · RAG · AWS Lambda

[Back to portfolio](../README.md)
