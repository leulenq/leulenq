<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg" />
  <img src="assets/banner-light.svg" alt="Leul Enquanhone. Applied AI, data science, computer vision. Statistics and Data Science at the University of Kentucky, May 2028." width="100%" />
</picture>

<p align="center">
  <a href="https://www.linkedin.com/in/leulenquanhone">LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:leulenq@gmail.com">Email</a> &nbsp;·&nbsp;
  Open to Summer 2027 internships in applied AI, ML, and data science
</p>

### Now

- **Co-founder & lead engineer, [Pholio](https://github.com/leulenq/pholio-app).** A two-sided platform where models build portfolios and agencies search and cast talent. Launching January 2027.
- **Undergraduate Research Assistant, Center for Applied AI (CAAI), UK.** Building an LLM knowledge tool for the College of Agriculture, Food and Environment that sorts news stories by strategic-plan topic and maps the Kentucky counties they mention to legislative districts. *In progress, internal.*
- **Student Coordinator, PlantAI Forge, Sapkota Lab.** An AI workbench for plant phenotyping and biological imaging, funded by a $24,798 CATS AI Research Challenge award. I helped write the proposal.

### Selected work

<table>
  <tr>
    <td width="50%"><a href="https://github.com/leulenq/pholio-app"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-pholio-dark.svg" /><img src="assets/card-pholio-light.svg" alt="Pholio: natural-language talent search" width="100%" /></picture></a></td>
    <td width="50%"><a href="https://github.com/Sapkota-Lab/StomatalPhenotypingPipeline"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-stomata-dark.svg" /><img src="assets/card-stomata-light.svg" alt="Stomatal Phenotyping Pipeline" width="100%" /></picture></a></td>
  </tr>
  <tr>
    <td width="50%"><a href="https://github.com/Sapkota-Lab/tomato-harvest-analysis-2026"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-harvest-dark.svg" /><img src="assets/card-harvest-light.svg" alt="2026 Tomato Harvest Analysis" width="100%" /></picture></a></td>
    <td width="50%"><a href="https://github.com/Sapkota-Lab/HarvestDB"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-harvestdb-dark.svg" /><img src="assets/card-harvestdb-light.svg" alt="HarvestDB" width="100%" /></picture></a></td>
  </tr>
  <tr>
    <td width="50%"><a href="https://github.com/Sapkota-Lab/ActinTrackCV"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-actin-dark.svg" /><img src="assets/card-actin-light.svg" alt="ActinTrackCV" width="100%" /></picture></a></td>
    <td width="50%"><a href="https://github.com/STA305-F26/project-wildlife-strikes-leulenq"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-birdstrike-dark.svg" /><img src="assets/card-birdstrike-light.svg" alt="What Makes a Bird Strike Damaging?" width="100%" /></picture></a></td>
  </tr>
</table>

<details>
<summary><b>What I built, project by project</b></summary>

<br />

**Pholio.** Built the product end to end using agentic coding tools: React web app, Node.js/PostgreSQL API, and a SwiftUI iOS app. For search, an LLM turns a casting brief into schema-validated filters on attributes talent chose to share. pgvector and keyword results are merged with reciprocal-rank fusion, and each match comes with an explanation. Face, age, and body attributes are kept out of search, and every AI feature is gated on consent.

**Stomatal Phenotyping Pipeline.** Fine-tuned YOLOv12 on 1,000+ expert-annotated boxes, holding out whole tomato varieties to prevent leakage (mAP50 0.88). Calibrated scores with Platt scaling into a human-review tier (93.4% recall) and an auto-accept tier (0.90 precision). Ran checkpointed production inference on UK's SLURM GPU cluster, and built an external benchmark that rejected models that didn't transfer across species.

**2026 Tomato Harvest Analysis.** Helped plant and harvest the trials, then turned the 20-sheet field workbook into a clean dataset with a full audit log. Ran separate analyses for the High Tunnel, Robinson, South Farm, and Princeton sites: genotype yield rankings, grade composition and marketable share, cumulative yield, and a °Brix study that found a yield–sweetness trade-off (r = −0.55). Each batch went to the PI as a report, and I flagged the limits of the unreplicated Princeton design.

**HarvestDB.** One of three developers on the lab's FastAPI/PostgreSQL/React app. Wrote the CSV upload validation, record CRUD, the importer for the cleaned workbook, and 29 pytest tests.

**ActinTrackCV.** Second author. Built the R Shiny interface and a synthetic ground-truth benchmark (subpixel motion, noise, photobleaching) whose accuracy gates run in CI.

**What Makes a Bird Strike Damaging?** Solo STA 305 project on 52,654 FAA wildlife-strike reports: cleaning, exploratory analysis, and logistic-regression models comparing altitude and speed as predictors of aircraft damage.

</details>

### Toolkit

**Languages** Python · R · SQL · JavaScript/TypeScript · Bash  
**AI & ML** PyTorch · scikit-learn · Ultralytics YOLO · OpenCV · LLM APIs · embeddings & hybrid retrieval  
**Data & infra** PostgreSQL/pgvector · pandas · tidyverse · FastAPI · React · Node.js · Docker · GitHub Actions · SLURM/HPC

<sub>Lexington, Kentucky · Most interested in AI for aviation and other safety-critical systems.</sub>
