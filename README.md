# MicroStructAI Essentials 2.1

A guided research interface with its own deployment and a frozen copy of the MicroStructAI v5.2 analysis code. This repository is independent of the existing apps.

Nine tools offer Basic and Advanced views. Switch to Advanced for extra metrics, distributions, per-frame flags and descriptive Pearson correlations. PDF reports, Excel workbooks and CSV tables are generated in memory.

Use **Samples** for worked examples or [download the complete collection](web/Samples.zip). Use **Analyze** to process your own files. The **Guide** explains the terms and quality checks.

| Tool | Input |
| --- | --- |
| Single cell | One centred, native 96 × 96 grayscale DPC crop, up to 1 MiB |
| Image structure | One 8-bit grayscale or RGB image up to one million pixels and 8 MiB |
| Compare masks | Two aligned binary masks up to one million pixels and 8 MiB each |
| Dynamic deformation | A single isolated cell image, 3–40 original images for visual review or 3–100 reviewed binary masks of a single tracked cell, numbered in time order. Confirm frame rate and identity. |
| Camera scale | CSV with at least two stage micrometer measurements per axis. Use the same acquisition settings. |
| Camera settings | Complete positive control and optional negative control. Use numbered PNG frames and compare 2–12 candidates. |
| Response time | 5–200 ordered CSV rows starting at zero seconds with an explicit validity flag. Declare the baseline and event. |
| Image quality | Single 8-bit image for exposure and contrast screening. |
| RBC aggregation | A still image, 2–200 ordered images or constant-rate MP4, MOV or AVI, 2–200 frames, up to 32 MiB and 16 million decoded channel pixels |

Uploads go to the server for analysis. Only use authorised, de-identified research files. The app does not intentionally archive uploaded files. Download results before leaving. Visual review is required for new single-cell and structure measurements. Practice results are precomputed and illustrate the interface. Scores can be withheld when quality checks fail. This software is for research and teaching only.

## Samples and attribution

The eight cell images are original-scale grayscale crops with renamed files from [Shrestha et al., erythroSight (2024), FRDR](https://doi.org/10.20383/103.0916), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The other images and recording are synthetic. See the [sample guide](web/Samples/Read%20me.txt) for details.

## Interpretation and checks

White shows the selected mask. In RBC aggregation the mask marks gaps between cells. Within-recording indices are exploratory. Quality exclusions remain missing. Shape change alone cannot establish mechanical stiffness. The synthetic timing curve has an event at 5 s and an event-relative half-time of 12.5 s. Correlations reuse frames and may share inputs. They do not establish independent effects. A negative-control false positive blocks the research preset. Test presets on independent recordings and never transfer synthetic settings to a real camera.

Run python checks.py for offline acceptance checks. Use python make_samples.py then python build_examples.py to regenerate teaching fixtures and all 19 result packages.

## Deployment

Streamlit Community Cloud uses the main branch and app.py. Use Python 3.13 and the pinned dependencies in requirements.txt. The app verifies the scientific files against VENDOR_MANIFEST.json on startup.
