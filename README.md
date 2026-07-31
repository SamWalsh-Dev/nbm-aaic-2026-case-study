# Architecting a High-Throughput Magnetic Resonance Imaging Workflow to Quantify Longitudinal Nucleus Basalis of Meynert Atrophy

During a six-week first-year doctoral rotation, I independently designed and implemented an end-to-end magnetic resonance imaging (MRI) workflow around published components. It organized and staged 11,201 T1-weighted scans from 2,579 participants in the Alzheimer's Disease Neuroimaging Initiative (ADNI). After layered image and segmentation checks, clinical-data matching, and restriction to observations that passed the workflow's final quality checks and had complete model data, the primary analysis included 5,491 observations from 1,864 participants across 66 sites.

The analysis found nearly threefold faster nucleus basalis of Meynert (NBM) loss among participants with Alzheimer's dementia at baseline than among cognitively normal participants. I completed the primary analysis within the rotation, prepared an accepted abstract during the following three-week submission window, and presented the work in person at the 2026 Alzheimer's Association International Conference (AAIC) in London.

## Headline metrics

| Metric | Value |
|---|---:|
| Scans staged / participants represented | **11,201 / 2,579** |
| Observations in the primary analysis | **5,491** |
| Participants in the primary analysis | **1,864** |
| Imaging sites | **66** |
| Annual NBM loss, Alzheimer's dementia / cognitively normal | **−13.97 / −5.05 mm³/year** |

The model estimated 8.93 additional cubic millimeters of annual NBM loss among participants with Alzheimer's dementia relative to cognitively normal participants (95% confidence interval, 5.31 to 12.54; p < 0.0001). In a separate sensitivity analysis, longComBat harmonized repeated measurements by scanner manufacturer. The diagnostic-group comparisons pointed in the same direction and remained statistically significant, although their estimated magnitudes changed. Because harmonization was performed at the manufacturer level, site- and protocol-specific variation may remain.

## Workflow architecture

The workflow used custom staging based on the Brain Imaging Data Structure (BIDS), available participant-level reports from MRIQC, an automated image-quality assessment tool, and two parallel processing branches. DnSeg, a published pretrained segmentation model, produced native-space NBM masks. Cross-sectional processing with the Computational Anatomy Toolbox 12 (CAT12) independently supplied total intracranial volume estimates and deformation fields. Their outputs came together for automated checks of mask shape and volume, spatial plausibility against the JuBrain Ch4p probabilistic atlas, change over time, and scanner-related outliers.

```mermaid
flowchart TD
    A[Preassembled ADNI T1-weighted scans + metadata<br/>11,201 scans · 2,579 participants] --> B[Custom staging based on BIDS conventions]
    B --> C[Image integrity + available MRIQC reports<br/>Scanner-stratified image-quality screening]
    C --> D[Published pretrained DnSeg v1.3<br/>native-space NBM masks]
    C --> E[Cross-sectional CAT12 anatomy processing<br/>total intracranial volume + deformation fields]
    D --> F[Multilevel NBM quality control]
    E --> F
    F --> G[Clinical + scanner integration<br/>final primary cohort]
    G --> H[Primary longitudinal mixed-effects model]
    G --> I[Manufacturer-level harmonization sensitivity]
    G --> J[Visit-level NBM-cognition models]
    H --> K[Aggregate conference results]
    I --> K
    J --> K
```

## Scope

This case study presents the workflow and its aggregate results; it is not a public release of the pipeline code. I designed the data organization and Slurm job orchestration, connected the segmentation and anatomy-processing branches, implemented the automated quality checks, assembled the longitudinal analysis dataset, and produced the models, figures, and reporting.

I did not develop or train DnSeg, create MRIQC or CAT12, build the Ch4p atlas, or collect the ADNI data. Because DnSeg was developed using 3-tesla data, applying it here to both 1.5- and 3-tesla scans does not by itself show equal performance across field strengths.

This project was a successful discovery-oriented research prototype. As a part-time MRI consultant for the Model Organism Development and Evaluation for Late-Onset Alzheimer's Disease (MODEL-AD) team at Indiana University School of Medicine, I build containerized, documented, high-throughput MRI workflows for high-performance computing and support their adoption through deployment, training, and handoff.

## Presentation

Walsh SP, Ahmadi B, Babajani-Feremi A. "Longitudinal MRI Reveals Accelerated Nucleus Basalis of Meynert Atrophy in Alzheimer's Disease Dementia." Alzheimer's Association International Conference, London, United Kingdom, 2026. Poster 0540. Accepted abstract and in-person poster presentation.

## Portfolio editions

- [Portfolio poster based on the AAIC 2026 presentation](poster/AAIC_2026_Poster_Portfolio_Edition_20260722.pdf)
- [AAIC 2026 abstract project summary and companion figures — portfolio edition](https://samwalsh-dev.github.io/nbm-aaic-2026-case-study/abstract/)

**Portfolio materials updated 22 July 2026 following a post-conference review.** I refined the workflow and model descriptions, verified the Figure 3 false-discovery-rate label, replaced participant imaging with a population-template schematic, and prepared aggregate-only public result figures. No analyses were rerun; the primary findings and model estimates are unchanged. These materials are not the accepted abstract or the poster as presented.

Figure 1 uses central views from the licensed MNI152NLin2009cAsym population-average template. Its custom bilateral location guides are enlarged for visibility and not to scale; they are not atlas regions of interest, participant data, or segmentation-model output. See [third-party notices](THIRD_PARTY_NOTICES.md) for the template source, license, and citations.

## Contact

- [GitHub profile](https://github.com/SamWalsh-Dev)
- [Email](mailto:samwalsh@ufl.edu)

This case study reports aggregate results only. Pipeline code and restricted ADNI data are not included. All downloadable figures and files in this release have been checked for public distribution.
