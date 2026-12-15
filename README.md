# Bhavana Peruri

**Machine learning systems · Inference engineering · Applied AI**

M.S. Computer Science, NYU Tandon — May 2027 · GPA 3.95 · IIT Guwahati

[LinkedIn](https://www.linkedin.com/in/bhavana-peruri/) · [Email](mailto:bhavanaperuri801@gmail.com)

I work on ML systems where computational constraints are part of the algorithm: exact search with fewer distance evaluations, high-resolution segmentation with bounded intermediate memory, and inference routing that accounts for the cost of failed generations.

## Start with the code

| Project | What to inspect | Reproduce |
| --- | --- | --- |
| [PromptPrint](https://github.com/bhavana301/PromtPrint) | OpenAI-compatible gateway; deterministic execution, restricted caching, cascade calibration, quality–cost–latency policy selection | [Docker and local setup](https://github.com/bhavana301/PromtPrint#deploy-the-gateway) · [CI](https://github.com/bhavana301/PromtPrint/actions) |
| [MineralVision](https://github.com/bhavana301/Coal-and-Mineral-Segmentation) | Swin2SR and SegFormer; streaming tiled inference, native CUDA mask decoding, specimen-level evaluation and Triton serving | [Tests and benchmark commands](https://github.com/bhavana301/Coal-and-Mineral-Segmentation#engineering-utilities) · [CI](https://github.com/bhavana301/Coal-and-Mineral-Segmentation/actions) |
| [GazeGuide](https://github.com/bhavana301/GazeGuide) | Webcam-based interaction, blink debouncing, cursor smoothing and calibration | [Source and setup](https://github.com/bhavana301/GazeGuide) |
| [Traffic analysis](https://github.com/bhavana301/Urban-Traffic-Flow-Analysis) | YOLOv9 detection, homography calibration, global track association, speed and crossing headway | [Replay example](https://github.com/bhavana301/Urban-Traffic-Flow-Analysis#run-the-reproducible-example) · [CI](https://github.com/bhavana301/Urban-Traffic-Flow-Analysis/actions) |
| [MacroDash](https://github.com/bhavana301/MacroDash) | Five-person NYU team app (Django REST, React/TypeScript). My part: API unit tests (97 passing in CI), Swagger/OpenAPI docs, TypeScript build fixes | Team project fork |

### Two engineering decisions worth exploring

- **PromptPrint:** A cheap initial model can become expensive when its output triggers escalation. The offline policy optimizer therefore evaluates entire cascades, accounts for tail latency, and abstains when the calibration or selection evidence is insufficient. [Methodology](https://github.com/bhavana301/PromtPrint/blob/main/docs/pareto-routing.md).
- **MineralVision:** A 4× spatial upscaling increases pixel count 16×. Streaming reconstruction and tile-local inference bound intermediate memory, with explicit context halos and numerical trade-offs. [Pipeline implementation](https://github.com/bhavana301/Coal-and-Mineral-Segmentation/blob/main/mineralvision/pipeline.py).

## Industry and research

The following are historical project outcomes; linked case studies describe the work separately from public, reproducible implementations.

| Experience | Technical contribution | Reported outcome |
| --- | --- | --- |
| [NYU CUSP — POLARIS](research/POLARIS.md) | Exact hyperspectral nearest-neighbor indexing and sensor-aware preprocessing | 92.3% candidate pruning; 10.5 ms query latency |
| [Coherent — semiconductor reliability](experience/coherent.md) (returning Spring 2027) | Python/SQL wafer qualification, GDS mapping, OCR verification and multimodal investigation | 92% processing-time reduction; 133K+ die IDs |
| [Chubu University — scientific imaging](https://github.com/bhavana301/Coal-and-Mineral-Segmentation) | Transformer segmentation and GPU inference | 0.95 held-out specimen IoU; 3.6× throughput |
| [EY — document forensics](experience/ey.md) | Layout-aware transformers, forgery localization and investigation workflows | 97.8% fraud recall at 2% FPR |
| [ISRO — weather forecasting](experience/isro.md) | Temporal forecasting, uncertainty quantification and rolling-window evaluation | 21% lower temperature MAE |
| [Cancer Moonshot — healthcare data platform](experience/cancer-moonshot.md) | Java/Spring Boot, SQL indexing and deployment automation | 85% lower query latency |

**Tools:** Python, C/C++, CUDA, Java, SQL, PyTorch, OpenCV, Transformers, NVIDIA Triton, ONNX, FastAPI, Docker, PostgreSQL.

Interested in full-time ML engineering, applied AI, inference infrastructure and software engineering roles starting May 2027.
