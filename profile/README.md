<p align="right"><a href="https://biohub.org"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/royerlab/.github/main/assets/biohub-logo-white.svg"><img src="https://raw.githubusercontent.com/royerlab/.github/main/assets/biohub-logo-black.svg" height="64" alt="Biohub"></picture></a></p>

![Zebrafish embryo imaged in the Royer Lab](https://github.com/royerlab/.github/blob/main/zebrafish_onblack.jpg)

# Royer Lab

The [Royer Lab](https://royerlab.org) at [Biohub](https://biohub.org), San Francisco, is a pluridisciplinary team of computer scientists, optical engineers, and biologists. Our goal is to build a time-resolved, multidimensional [atlas of vertebrate development using zebrafish as a model organism](https://zebrahub.org). To get there, we design and build state-of-the-art light-sheet microscopes, and develop deep learning–based methods to process, analyse, track, and visualise the data they produce.

This organisation is a satellite of [Biohub's main GitHub organisation](https://github.com/czbiohub-sf/) and hosts the open-source projects developed by members of the lab. Everything here is free to use; most projects are on PyPI, and many come with a paper.

**Jump to:** [Cell tracking](#-cell-tracking--lineages) · [Visualisation](#-visualisation-in-the-browser) · [AI for image analysis](#-ai-for-image-analysis) · [Image restoration](#-image-restoration) · [Microscopes](#-microscopes--lab-automation) · [Big-data processing](#-big-image-data) · [Atlases](#-atlases--biology) · [Utilities](#-utilities) · [Papers](#-papers)

> 📄 *paper* links go to the published version; 📝 *preprint* links go to the preprint, often our longer "director's cut" with extra material.

---

## 🧬 Cell tracking & lineages

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/royerlab/ultrack"><img src="https://raw.githubusercontent.com/royerlab/.github/main/assets/ultrack.jpg" width="420" alt="Ultrack"></a><br>
<b><a href="https://github.com/royerlab/ultrack">Ultrack</a></b>: cell tracking and segmentation that weighs many segmentation hypotheses at once, scaling to terabyte 3D+t datasets with or without deep learning.<br>
<sub><a href="https://royerlab.github.io/ultrack">docs</a> · 📄 <a href="https://doi.org/10.1038/s41592-025-02778-0">Nature Methods ’25</a> · 📝 <a href="https://doi.org/10.1101/2024.09.02.610652">preprint</a> · 📄 <a href="https://doi.org/10.1007/978-3-031-72986-7_3">ECCV ’24</a> · 📝 <a href="https://arxiv.org/abs/2308.04526">preprint</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/royerlab/hoct"><img src="https://raw.githubusercontent.com/royerlab/.github/main/assets/hoct.png" width="420" alt="HOCT"></a><br>
<b><a href="https://github.com/royerlab/hoct">HOCT</a></b>: the Higher-Order Cell Tracking Transformer. Track cells from images and masks without writing code, then correct the result incrementally.<br>
<sub><a href="https://royerlab.github.io/hoct/">docs</a> · <code>pip install hoct</code> · 📝 <a href="https://arxiv.org/abs/2607.11754">preprint</a></sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/royerlab/tracksdata"><img src="https://raw.githubusercontent.com/royerlab/.github/main/assets/tracksdata.png" width="420" alt="tracksdata"></a><br>
<b><a href="https://github.com/royerlab/tracksdata">tracksdata</a></b>: a shared graph data structure for multi-object tracking, with in-memory and SQL backends, standard node/edge operators, and solvers.<br>
<sub><a href="https://royerlab.github.io/tracksdata/">docs</a> · <code>pip install tracksdata</code></sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/royerlab/trackedit"><img src="https://raw.githubusercontent.com/royerlab/.github/main/assets/trackedit.jpg" width="420" alt="TrackEdit"></a><br>
<b><a href="https://github.com/royerlab/trackedit">TrackEdit</a></b>: napari widgets to proofread, edit, and annotate Ultrack tracking results.<br>
<sub><a href="https://github.com/royerlab/trackedit">repo</a></sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/royerlab/celltrack-bench"><img src="https://raw.githubusercontent.com/royerlab/.github/main/assets/celltrack-bench.png" width="420" alt="CellTrack-Bench"></a><br>
<b><a href="https://github.com/royerlab/celltrack-bench">CellTrack-Bench</a></b>: a benchmark that tests whether vision–language models can make the cell-tracking calls that specialised trackers get wrong.<br>
<sub>📝 <a href="https://arxiv.org/abs/2610.31566">preprint</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/royerlab/kaggle-cell-tracking-competition"><img src="https://raw.githubusercontent.com/royerlab/.github/main/assets/kaggle.jpg" width="420" alt="Kaggle cell tracking baseline"></a><br>
<b><a href="https://github.com/royerlab/kaggle-cell-tracking-competition">Cell Tracking During Development</a></b>: the baseline (3D U-Net + transformer linker) for our Kaggle competition on 3D+t tracking with sparse ground truth.<br>
<sub><a href="https://kaggle.com/competitions/biohub-cell-tracking-during-development">competition</a></sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/royerlab/in-silico-fate-mapping"><img src="https://raw.githubusercontent.com/royerlab/.github/main/assets/fate-mapping.jpg" width="420" alt="in silico fate mapping"></a><br>
<b><a href="https://github.com/royerlab/in-silico-fate-mapping">in silico fate mapping</a></b>: a napari plugin that predicts where cells go (or came from) by advecting picked points through tracking data.<br>
<sub><code>pip install in-silico-fate-mapping</code></sub>
</td>
<td width="50%" valign="top"></td>
</tr>
</table>

## 🌐 Visualisation in the browser

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/royerlab/luxar"><img src="https://raw.githubusercontent.com/royerlab/.github/main/assets/luxar.jpg" width="420" alt="Luxar"></a><br>
<b><a href="https://github.com/royerlab/luxar">Luxar</a></b>: compile arbitrarily large n-dimensional scenes (points, lines, meshes, and volumes fitted as Gaussian splats) and stream them to any browser. A 3.6 GB light-sheet stack becomes 2 MB.<br>
<sub><a href="https://demos.luxarviewer.dev">live demos</a> · <a href="https://royerlab.github.io/luxar/">docs</a> · <code>pip install luxar</code> · 📝 <a href="https://doi.org/10.64898/2026.09.22.753676">preprint</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/royerlab/inTRACKtive"><img src="https://raw.githubusercontent.com/royerlab/.github/main/assets/intracktive.jpg" width="420" alt="inTRACKtive"></a><br>
<b><a href="https://github.com/royerlab/inTRACKtive">inTRACKtive</a></b>: explore and share terabyte-scale 3D cell-tracking data in the browser, with no install and no download. It powers the <a href="https://virtual-embryo-zoo.sf.czbiohub.org">Virtual Embryo Zoo</a>.<br>
<sub><a href="https://intracktive.sf.czbiohub.org">app</a> · 📄 <a href="https://doi.org/10.1038/s41592-025-02777-1">Nature Methods ’25</a> · 📝 <a href="https://doi.org/10.1101/2024.10.18.618998">preprint</a></sub>
</td>
</tr>
</table>

## 🤖 AI for image analysis

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/royerlab/napari-chatgpt"><img src="https://raw.githubusercontent.com/royerlab/.github/main/assets/omega.jpg" width="420" alt="Omega"></a><br>
<b><a href="https://github.com/royerlab/napari-chatgpt">Omega (napari-chatgpt)</a></b>: a conversational LLM agent inside napari that writes and runs image-analysis code, builds widgets, and fixes its own mistakes. It works with OpenAI, Anthropic, and Gemini models.<br>
<sub><code>pip install napari-chatgpt</code> · 📄 <a href="https://doi.org/10.1038/s41592-024-02310-w">Nature Methods ’24</a> · 📝 <a href="https://doi.org/10.5281/zenodo.10828225">preprint</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/royerlab/napari-mcp"><img src="https://raw.githubusercontent.com/royerlab/.github/main/assets/napari-mcp.jpg" width="420" alt="napari-mcp"></a><br>
<b><a href="https://github.com/royerlab/napari-mcp">napari-mcp</a></b>: an MCP server that lets Claude, ChatGPT, Cursor, and other AI assistants drive a live napari viewer.<br>
<sub><a href="https://royerlab.github.io/napari-mcp/">docs</a> · <code>pip install napari-mcp</code></sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/royerlab/napari-segment-anything"><img src="https://raw.githubusercontent.com/royerlab/.github/main/assets/sam.jpg" width="420" alt="napari-segment-anything"></a><br>
<b><a href="https://github.com/royerlab/napari-segment-anything">napari-segment-anything</a></b>: Meta's Segment Anything (SAM) in napari. Click or box an object and get its mask in real time.<br>
<sub><code>pip install napari-segment-anything</code></sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/royerlab/napari-segment-anything-2"><img src="https://raw.githubusercontent.com/royerlab/.github/main/assets/sam2.jpg" width="420" alt="napari-segment-anything-2"></a><br>
<b><a href="https://github.com/royerlab/napari-segment-anything-2">napari-segment-anything-2</a></b>: SAM 2 in napari, for promptable segmentation of images <i>and</i> videos.<br>
<sub><code>pip install napari-segment-anything-2</code></sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/royerlab/litemind"><img src="https://raw.githubusercontent.com/royerlab/.github/main/assets/litemind.png" width="420" alt="LiteMind"></a><br>
<b><a href="https://github.com/royerlab/litemind">LiteMind</a></b>: one Python API over OpenAI, Anthropic, Gemini, and Ollama, plus an agent framework with tools, RAG, and multimodal inputs. Omega is built on it.<br>
<sub><code>pip install litemind</code></sub>
</td>
<td width="50%" valign="top"></td>
</tr>
</table>

## ✨ Image restoration

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/royerlab/aydin"><img src="https://raw.githubusercontent.com/royerlab/.github/main/assets/aydin.png" width="420" alt="Aydin"></a><br>
<b><a href="https://github.com/royerlab/aydin">Aydin</a></b>: user-friendly, self-supervised, auto-tuned denoising for n-dimensional images, with a GUI, a CLI, and an API.<br>
<sub><a href="https://royerlab.github.io/aydin/">docs</a> · <code>pip install aydin</code> · <a href="https://doi.org/10.5281/zenodo.5654826">cite</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/czbiohub-sf/noise2self"><img src="https://raw.githubusercontent.com/royerlab/.github/main/assets/noise2self.jpg" width="420" alt="Noise2Self"></a><br>
<b><a href="https://github.com/czbiohub-sf/noise2self">Noise2Self</a></b>: blind denoising by self-supervision. It needs no clean data, only noisy images. It is the theory behind Aydin.<br>
<sub>📄 <a href="https://proceedings.mlr.press/v97/batson19a.html">ICML ’19</a> · 📝 <a href="https://arxiv.org/abs/1901.11365">preprint</a> · <a href="https://www.youtube.com/watch?v=WNNygnfM8wQ">talk</a></sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/royerlab/ssi-code"><img src="https://raw.githubusercontent.com/royerlab/.github/main/assets/ssi.png" width="420" alt="SSI deconvolution"></a><br>
<b><a href="https://github.com/royerlab/ssi-code">SSI</a></b>: deconvolution by noise-tolerant self-supervised inversion. It needs no signal prior, no noise estimate, and no clean training data.<br>
<sub>📝 <a href="https://arxiv.org/abs/2006.06156">preprint</a></sub>
</td>
<td width="50%" valign="top"></td>
</tr>
</table>

## 🔬 Microscopes & lab automation

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/royerlab/daxi"><img src="https://raw.githubusercontent.com/royerlab/.github/main/assets/daxi.jpg" width="420" alt="DaXi"></a><br>
<b><a href="https://github.com/royerlab/daxi">DaXi</a></b>: a high-resolution, large-volume, multi-view single-objective light-sheet microscope (450 nm × 2 µm over 3 × 0.8 × 0.3 mm). Blueprints and code.<br>
<sub>📄 <a href="https://doi.org/10.1038/s41592-022-01417-2">Nature Methods ’22</a> · 📝 <a href="https://doi.org/10.1101/2020.09.22.309229">preprint</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/royerlab/opensimview"><img src="https://raw.githubusercontent.com/royerlab/.github/main/assets/opensimview.jpg" width="420" alt="OpenSimView"></a><br>
<b><a href="https://github.com/royerlab/opensimview">OpenSimView</a></b>: everything you need to build a simultaneous multi-view light-sheet microscope: parts list, CAD, control software, and processing pipeline.<br>
<sub><a href="https://github.com/royerlab/opensimview/wiki">build guide</a></sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/royerlab/ZAF"><img src="https://raw.githubusercontent.com/royerlab/.github/main/assets/zaf.jpg" width="420" alt="ZAF"></a><br>
<b><a href="https://github.com/royerlab/ZAF">ZAF</a></b>: the first open-source, fully automated zebrafish feeder. It is cheap, modular, and density-aware (ZAF+).<br>
<sub>📄 <a href="https://doi.org/10.7554/eLife.74234">eLife ’21</a> · 📝 <a href="https://doi.org/10.1101/2021.04.28.441879">preprint</a></sub>
</td>
<td width="50%" valign="top"></td>
</tr>
</table>

## 💾 Big image data

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/royerlab/dexp"><img src="https://raw.githubusercontent.com/royerlab/.github/main/assets/dexp.jpg" width="420" alt="DEXP"></a><br>
<b><a href="https://github.com/royerlab/dexp">DEXP</a></b>: GPU-accelerated processing and rendering of light-sheet datasets (napari, CuPy, Zarr, Dask), from raw data to MP4 in a single command.<br>
<sub><a href="https://royerlab.github.io/dexp">docs</a> · <code>pip install dexp</code></sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/royerlab/cuws"><img src="https://raw.githubusercontent.com/royerlab/.github/main/assets/cuws.png" width="420" alt="CuWS"></a><br>
<b><a href="https://github.com/royerlab/cuws">CuWS</a></b>: watershed segmentation from minima on the GPU (CuPy).<br>
<sub><code>pip install cuws</code></sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/royerlab/softcopy"><img src="https://raw.githubusercontent.com/royerlab/.github/main/assets/softcopy.png" width="420" alt="softcopy"></a><br>
<b><a href="https://github.com/royerlab/softcopy">softcopy</a></b>: copies Zarr archives off a microscope <i>while they are still being acquired</i>, at low I/O priority.<br>
<sub><code>pip install softcopy</code></sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/royerlab/czpeedy"><img src="https://raw.githubusercontent.com/royerlab/.github/main/assets/czpeedy.png" width="420" alt="czpeedy"></a><br>
<b><a href="https://github.com/royerlab/czpeedy">czpeedy</a></b>: benchmarks TensorStore specs (codec, chunking, compression) to find the fastest write settings for your machine and data.<br>
<sub><code>pip install czpeedy</code></sub>
</td>
</tr>
</table>

## 🐟 Atlases & biology

<table>
<tr>
<td width="50%" valign="top">
<a href="https://zebrahub.org"><img src="https://raw.githubusercontent.com/royerlab/.github/main/assets/zebrahub.jpg" width="420" alt="Zebrahub"></a><br>
<b><a href="https://zebrahub.org">Zebrahub</a></b>: a multimodal atlas of zebrafish development that combines single-cell sequencing with light-sheet lineage tracking. Paper code: <a href="https://github.com/royerlab/zebrahub-paper-umap-3d">3D UMAPs</a>, <a href="https://github.com/royerlab/zebrahub-paper-hcr-analysis">HCR analysis</a>, <a href="https://github.com/royerlab/zebrahub-protocols">protocols</a>.<br>
<sub><a href="https://zebrahub.org">atlas</a> · 📄 <a href="https://doi.org/10.1016/j.cell.2024.09.047">Cell ’24</a> · 📝 <a href="https://doi.org/10.1101/2023.03.06.531398">preprint</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/royerlab/cytoself"><img src="https://raw.githubusercontent.com/royerlab/.github/main/assets/cytoself.jpg" width="420" alt="cytoself"></a><br>
<b><a href="https://github.com/royerlab/cytoself">cytoself</a></b>: self-supervised deep learning that maps protein subcellular localisation from images, applied to the <a href="https://opencell.czbiohub.org/">OpenCell</a> library.<br>
<sub><code>pip install cytoself</code> · 📄 <a href="https://doi.org/10.1038/s41592-022-01541-z">Nature Methods ’22</a> · 📝 <a href="https://doi.org/10.1101/2021.03.29.437595">preprint</a></sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/royerlab/tfm-perturbation"><img src="https://raw.githubusercontent.com/royerlab/.github/main/assets/tfm-perturbation.png" width="420" alt="tfm-perturbation"></a><br>
<b><a href="https://github.com/royerlab/tfm-perturbation">tfm-perturbation</a></b>: tabular foundation models (TabICL, TabPFN) for predicting how cells respond to genetic perturbations, including in cell types never seen in training.<br>
<sub>📝 <a href="https://doi.org/10.64898/2026.06.28.735106">preprint</a></sub>
</td>
<td width="50%" valign="top"></td>
</tr>
</table>

## 🧰 Utilities

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/royerlab/arbol"><img src="https://raw.githubusercontent.com/royerlab/.github/main/assets/arbol.jpg" width="420" alt="arbol"></a><br>
<b><a href="https://github.com/royerlab/arbol">arbol</a></b>: tree-structured, coloured, timed console printouts that follow the structure of your code. A drop-in for <code>print</code>.<br>
<sub><code>pip install arbol</code></sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/royerlab/slurmkit"><img src="https://raw.githubusercontent.com/royerlab/.github/main/assets/slurmkit.png" width="420" alt="slurmkit"></a><br>
<b><a href="https://github.com/royerlab/slurmkit">slurmkit</a></b>: submit Python functions as SLURM jobs, with dependencies, in a few lines.<br>
<sub><code>pip install git+https://github.com/royerlab/slurmkit</code></sub>
</td>
</tr>
</table>

---

## 📚 Papers

Published version first, then the preprint, which often has more detail.

- **Luxar**: Royer L.A. (2026). *Luxar: Gaussian splatting for microscopy and scalable interactive web visualisation of multidimensional scientific data.* [📝 bioRxiv](https://doi.org/10.64898/2026.09.22.753676) · [📝 Zenodo](https://doi.org/10.5281/zenodo.22912049)
- **tfm-perturbation**: Palla G., Hillsley A., Kim Y.-J., Royer L.A. (2026). *Tabular Foundation Models Are Competitive Cellular Perturbation Predictors Across Biological Scales.* [📝 bioRxiv](https://doi.org/10.64898/2026.06.28.735106)
- **CellTrack-Bench**: Theodoro I., Bragantini J., Royer L.A. (2026). *CellTrack-Bench: Microscopic Cell Tracking Benchmark for Vision–Language Models.* [📝 arXiv](https://arxiv.org/abs/2610.31566)
- **HOCT**: Bragantini J., Theodoro I., Royer L.A. (2026). *Higher-Order Cell Tracking Transformer.* [📝 arXiv](https://arxiv.org/abs/2607.11754)
- **Ultrack**: Bragantini J. et al. (2025). *Ultrack: pushing the limits of cell tracking across biological scales.* **Nature Methods**. [📄 paper](https://doi.org/10.1038/s41592-025-02778-0) · [📝 bioRxiv](https://doi.org/10.1101/2024.09.02.610652)
- **inTRACKtive**: Huijben T.A.P.M. et al. (2025). *inTRACKtive: a web-based tool for interactive cell tracking visualization.* **Nature Methods**. [📄 paper](https://doi.org/10.1038/s41592-025-02777-1) · [📝 bioRxiv](https://doi.org/10.1101/2024.10.18.618998)
- **Ultrack algorithm**: Bragantini J., Lange M., Royer L.A. (2024). *Large-Scale Multi-Hypotheses Cell Tracking Using Ultrametric Contours Maps.* **ECCV 2024**. [📄 paper](https://doi.org/10.1007/978-3-031-72986-7_3) · [📝 arXiv](https://arxiv.org/abs/2308.04526)
- **Zebrahub**: Lange M. et al. (2024). *A multimodal zebrafish developmental atlas reveals the state-transition dynamics of late-vertebrate pluripotent axial progenitors.* **Cell**. [📄 paper](https://doi.org/10.1016/j.cell.2024.09.047) · [📝 bioRxiv](https://doi.org/10.1101/2023.03.06.531398)
- **Omega**: Royer L.A. (2024). *Omega: harnessing the power of large language models for bioimage analysis.* **Nature Methods**. [📄 paper](https://doi.org/10.1038/s41592-024-02310-w) · [📝 preprint (Zenodo)](https://doi.org/10.5281/zenodo.10828225)
- **DaXi**: Yang B. et al. (2022). *DaXi: high-resolution, large imaging volume and multi-view single-objective light-sheet microscopy.* **Nature Methods**. [📄 paper](https://doi.org/10.1038/s41592-022-01417-2) · [📝 bioRxiv](https://doi.org/10.1101/2020.09.22.309229)
- **cytoself**: Kobayashi H., Cheveralls K.C., Leonetti M.D., Royer L.A. (2022). *Self-supervised deep learning encodes high-resolution features of protein subcellular localization.* **Nature Methods**. [📄 paper](https://doi.org/10.1038/s41592-022-01541-z) · [📝 bioRxiv](https://doi.org/10.1101/2021.03.29.437595)
- **ZAF**: Lange M. et al. (2021). *ZAF, the first open source fully automated feeder for aquatic facilities.* **eLife**. [📄 paper](https://doi.org/10.7554/eLife.74234) · [📝 bioRxiv](https://doi.org/10.1101/2021.04.28.441879)
- **SSI**: Kobayashi H., Solak A.C., Batson J., Royer L.A. (2020). *Image Deconvolution via Noise-Tolerant Self-Supervised Inversion.* [📝 arXiv](https://arxiv.org/abs/2006.06156)
- **Noise2Self**: Batson J., Royer L.A. (2019). *Noise2Self: Blind Denoising by Self-Supervision.* **ICML 2019**. [📄 paper](https://proceedings.mlr.press/v97/batson19a.html) · [📝 arXiv](https://arxiv.org/abs/1901.11365)

The full list of our preprints and workshop papers, with PDF copies, is in [royerlab/preprints](https://github.com/royerlab/preprints).

---

## About napari

The [napari](https://github.com/napari) organisation and repositories were created by Loic, who started the project with [Juan Nunez-Iglesias](https://github.com/jni). Juan tells the story of its birth in [*Introducing napari: a fast n-dimensional image viewer in Python*](https://ilovesymposia.com/2019/10/24/introducing-napari-a-fast-n-dimensional-image-viewer-in-python/) (2019). Loic is no longer an active maintainer: napari has taken on a bright life of its own and is maintained by a vibrant, talented team of core developers, the best possible outcome.

## About Biohub

[Biohub](https://biohub.org) is a nonprofit research institute whose mission is to cure or prevent all disease, by combining frontier AI with frontier biology. Biohub has sites in San Francisco, Chicago, and New York, and makes [its tools and AI models](https://biohub.org/ai-models/) available to scientists worldwide, free of charge.

## Contact us

The organisation is maintained by [Loic Royer](https://github.com/royerloic) and the team. For a bug report or a question about a project, please [open an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/about-issues) on that project.

Interested in working with us? See our [job openings](https://biohub.org/careers/). Lab news is posted on [LinkedIn](https://www.linkedin.com/in/loicaroyer/), [Bluesky](https://bsky.app/profile/loicaroyer.bsky.social), [X](https://x.com/loicaroyer), and [Threads](https://www.threads.com/@royerloic).

## History

Some repositories here predate Loic joining Biohub as a group leader. Earlier projects from Loic's postdoc years at [MPI-CBG](https://www.mpi-cbg.de/) (with [Gene Myers](https://www.mpi-cbg.de/research/researchgroups/currentgroups/gene-myers/group-leader)) and [HHMI Janelia](https://www.janelia.org/) (with [Philipp Keller](https://www.hhmi.org/scientists/philipp-j-keller)) live in other organisations:

- [ClearVolume](https://github.com/ClearVolume/clearvolume): real-time 3D visualisation for light-sheet microscopes ([Nature Methods 2015](https://doi.org/10.1038/nmeth.3372)). The same organisation holds its GPU and memory libraries: [ClearCL](https://github.com/ClearVolume/clearcl) (an object-oriented OpenCL API, later the foundation of CLIJ), [CoreMem](https://github.com/ClearVolume/coremem), [ClearGL](https://github.com/ClearVolume/cleargl), and [ClearCUDA](https://github.com/ClearVolume/clearcuda).
- [AutoPilot](https://github.com/MicroscopeAutoPilot/autopilot): adaptive light-sheet microscopy that keeps long time-lapses in focus as embryos grow ([Nature Biotechnology 2016](https://doi.org/10.1038/nbt.3708)).
- [CARE / CSBDeep](https://github.com/CSBDeep/CSBDeep): content-aware image restoration with deep learning ([Nature Methods 2018](https://doi.org/10.1038/s41592-018-0216-7)), with the Myers and Jug labs.
- [CLIJ](https://github.com/clij/clij): GPU-accelerated image processing for Fiji, built on ClearCL with Robert Haase ([Nature Methods 2020](https://doi.org/10.1038/s41592-019-0650-1)), today continued as [clEsperanto](https://github.com/clEsperanto).
- [sqeazy](https://github.com/sqeazy/sqeazy): fast, flexible compression for volumetric microscopy data.
- [Parallel Hierarchies](https://github.com/ParallelHierarchies/ParallelHierarchies): a visualisation for cross-tabulating hierarchical categorical data ([Computers & Graphics 2018](https://doi.org/10.1016/j.cag.2018.07.009)).
- Microscope-control components from the ClearControl era, still in this organisation: Java bindings for hardware ([aptj](https://github.com/royerlab/aptj), [dmp40j](https://github.com/royerlab/dmp40j), [mirao52j](https://github.com/royerlab/mirao52j), [asdkj](https://github.com/royerlab/asdkj)), [turbojpegj](https://github.com/royerlab/turbojpegj), [EasyScopy](https://github.com/royerlab/easyscopy), and [pysimbryo](https://github.com/royerlab/pysimbryo). Their successor is [OpenSimView](https://github.com/royerlab/opensimview).
