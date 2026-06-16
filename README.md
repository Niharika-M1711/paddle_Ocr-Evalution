Here it is — copy this exactly into your GitHub repo:

---

# OCR Evaluation

After the PaddleOCR baseline evaluation, I had a clear picture of where it fails. Handwritten documents came in at 14.4%. Severely degraded invoices came back at 0%. Scene text was inconsistent — perfect on clean images, completely broken on mixed layouts.

This project is about fixing those failures. For each problem category I tested a specific solution and measured whether it actually helped.

---

## Why I built this

Running one OCR engine on every document is not enough for production. Different document types need different approaches. The question was: what is the right approach for each type, and how do we decide automatically which one to use?

I tested three fixes:

- Preprocessing (denoising + contrast enhancement) on degraded documents
- Upscaling on scene text
- GPT-4 Vision as a fallback for handwritten text

Then I built a confidence-based routing system to decide automatically which approach to trigger.

---

## What I built

**evaluate.py** — core evaluation pipeline. Loads PaddleOCR once, runs it across all 36 images, computes accuracy, CER, WER, confidence, and missing words per image. Saves everything to CSV.

**evaluate_preprocess.py** — same pipeline but applies OpenCV denoising and contrast enhancement to degraded images before passing them to PaddleOCR. Saves a before vs after comparison.

**evaluate_upscale.py** — upscales scene text images 2x before OCR. Tests whether higher resolution helps the model detect small or stylised text.

**openai_ocr.py** — sends handwritten invoice images to GPT-4 Vision via the OpenAI API. Extracts text and compares directly against PaddleOCR output on the same images.

**confidence_threshold.py** — the routing system. Runs PaddleOCR, reads the average confidence score, and decides whether to accept the output or route to GPT-4 Vision.

**ocr_engine.py** — PaddleOCR loader and text extractor. Kept separate so switching to a different engine later only requires changing this file.

**metrics.py** — accuracy, CER, WER, missing word functions. CER and WER use a custom Levenshtein implementation — no external library needed.

**preprocess.py** — OpenCV preprocessing: Gaussian blur for denoising, CLAHE for contrast enhancement.

**upscale.py** — OpenCV upscaling with cubic interpolation.

---

## Results

### Baseline PaddleOCR

| Category | Accuracy | CER | WER |
|---|---|---|---|
| Receipts | 97.1% | 18.6% | 26.5% |
| Dense Text | 85.6% | 29.2% | 44.6% |
| Printed | 82.0% | 41.4% | 58.1% |
| Scene Text | 50.0% | 17.8% | 50.0% |
| Degraded | 46.4% | 60.2% | 73.3% |
| Handwritten | 14.4% | 70.9% | 93.0% |

---

### Preprocessing on degraded images

| Image | Before | After | Change |
|---|---|---|---|
| degraded_000 | 89.7% | 89.7% | No change |
| degraded_001 | 0.0% | 0.0% | No change |
| degraded_002 | 85.7% | 85.7% | No change |
| degraded_003 | 50.7% | 50.7% | No change |
| degraded_004 | 52.2% | 52.2% | No change |
| degraded_005 | 0.0% | 0.0% | No change |

No improvement across any image. The two images that were at 0% stayed at 0%. The ink was too faded for the model to detect text regions at all — preprocessing cannot fix a detection failure, only a recognition one.

---

### Upscaling on scene text

| Image | GT | OCR Output | Before | After | Change |
|---|---|---|---|---|---|
| scene_000 | LAKES | eles | 100.0% | 0.0% | Worse |
| scene_001 | SUNIL | NINNS | 100.0% | 0.0% | Worse |
| scene_002 | 200 | 200 | 100.0% | 100.0% | No change |
| scene_003 | ENJOY | — | 0.0% | 0.0% | No change |
| scene_004 | HOUSE | ROUSE | 0.0% | 0.0% | No change |
| scene_005 | NOW | MON | 0.0% | 0.0% | No change |

Upscaling made two passing images fail. scene_000 went from 100% to 0% — "LAKES" became "eles" after upscaling distorted the letterforms. The images that were already failing did not improve.

---

### GPT-4 Vision on handwritten

| Image | PaddleOCR | GPT-4 Vision | Improvement |
|---|---|---|---|
| handwritten_000 | 14.3% | 100.0% | +85.7% |
| handwritten_001 | 11.1% | 88.9% | +77.8% |
| handwritten_002 | 50.0% | 100.0% | +50.0% |
| handwritten_003 | 0.0% | 71.4% | +71.4% |
| handwritten_004 | 0.0% | 66.7% | +66.7% |
| handwritten_005 | 11.1% | 88.9% | +77.8% |

**Average: 14.4% → 86.1% (+71.7%)**

This is the only fix that actually worked. GPT-4 Vision is not perfect — it occasionally makes small errors like writing "Wili" instead of "Will" — but it is a completely different league compared to PaddleOCR on handwritten text.

---

## The routing system

Every image PaddleOCR struggled with had a noticeably lower confidence score. Setting the threshold at 95% correctly identified all the problematic documents.

```
Run PaddleOCR
    ↓
Average confidence >= 95%?
    ↓ Yes               ↓ No
Accept output       Route to GPT-4 Vision
```

This keeps API costs low — GPT-4 Vision is only called when PaddleOCR is not confident. For receipts and standard printed invoices, no fallback is needed.

---

## What I learned

Preprocessing and upscaling only help in narrow situations. For minor noise they can improve things slightly. For severely degraded documents or images where the model cannot find text regions at all, they do nothing or make things worse.

The real fix for hard cases is a better model. GPT-4 Vision handles handwriting because it was trained on a much wider variety of text. For production use the right architecture is routing — fast cheap model first, expensive model only when needed.

---

## Project structure

```
OCR_Evalution/
├── evaluate.py
├── evaluate_preprocess.py
├── evaluate_upscale.py
├── openai_ocr.py
├── confidence_threshold.py
├── ocr_engine.py
├── metrics.py
├── config.py
├── preprocess.py
├── upscale.py
├── requirements.txt
├── Data/
│   ├── degraded/
│   ├── printed/
│   ├── dense_text/
│   ├── handwritten/
│   ├── receipts/
│   └── scene_text/
└── results/
    ├── degraded_comparison.csv
    ├── handwritten_comparison.csv
    ├── scene_comparison.csv
    └── confidence_threshold.png
```

---

## Setup

```bash
pip install paddleocr paddlepaddle opencv-python openai langdetect
```

Add your OpenAI API key to the `.env` file before running openai_ocr.py.

```bash
python evaluate.py
python evaluate_preprocess.py
python evaluate_upscale.py
python openai_ocr.py
python confidence_threshold.py
```

---

## Key takeaway

For clean printed invoices PaddleOCR at 95% confidence threshold is production ready. For handwritten documents route to GPT-4 Vision — the improvement is too large to ignore. Do not rely on preprocessing or upscaling for severely degraded documents — they will not help and can make things worse.
