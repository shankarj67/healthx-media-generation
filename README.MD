# HealthX — Consistent Media Generation on Serverless GPUs

**Course:** DataTalks.Club — Production AI Agents for Generative Media  
**Homework:** 01 — Consistent Media Generation on Serverless GPUs

## Project overview

This project explores consistent AI-generated media production using a serverless GPU endpoint.

The fictional HealthX campaign focuses on Vitamin D and Vitamin B12 awareness, vegetarian nutrition, and general wellness.

## Model and infrastructure

- **Model:** Efficient-Large-Model/Sana_1600M_1024px_diffusers
- **Platform:** Nebius Serverless AI Endpoint
- **GPU:** NVIDIA L40S
- **Region:** eu-north1
- **Billing:** Preemptible
- **Hourly rate:** $0.81/hour
- **Image dimensions:** 512 × 512
- **Inference steps:** 20
- **Guidance scale:** 4.5
- **Seed:** 7

## Results

- 10 images generated
- Median generation latency: 3.245 seconds
- Batch generation time: 32.645 seconds
- Model loading time: 48.838 seconds
- Projected cost at 1,000 assets: approximately $0.000770 per asset

## Repository structure

```text
.
├── HOMEWORK1.ipynb
├── runs/
│   └── healthx-homework-01-*/
│       ├── generated images
│       ├── healthx_run.json
│       └── metrics_batch.json
├── README.md
└── .gitignore
```

## Reproducibility

The notebook documents the generation workflow, prompts, configuration, timing measurements, and generated assets.

The `runs/` directory preserves the generated images and associated run metadata.

## Notes

The endpoint was used for the generation experiment and should be stopped after the workload is complete.