---
title: "TOAD v1.0: A Python framework for detecting abrupt shifts and coherent spatial domains in Earth-system data"
collection: publications
permalink: /publications/articles/harteg-2026
citation: "Harteg, J., Röhrich, L., De Maeyer, K., <b>Garbe, J.</b>, Sakschewski, B., Klose, A. K., Donges, J. F., Winkelmann, R., Loriani, S.: <i>TOAD v1.0: A Python framework for detecting abrupt shifts and coherent spatial domains in Earth-system data</i>, Geoscientific Model Development, 19, 12029–12060, DOI: <a href='https://doi.org/10.5194/gmd-19-12029-2026'>10.5194/gmd-19-12029-2026</a>, 2026. <span style='color: LimeGreen;' title='Open Access'><i class='ai ai-open-access' aria-hidden='true'></i></span>"
doi: 10.5194/gmd-19-12029-2026
date: 2026-12-17
venue: "Geoscientific Model Development"
---

## Abstract
<div style="float: left; margin-right: 10px; width: 400px;">
    <img src="https://gmd.copernicus.org/articles/19/12029/2026/gmd-19-12029-2026-avatar-web.png">
</div>
Large-scale, nonlinear, abrupt, and potentially irreversible transitions in major Earth-system components are becoming increasingly likely under human pressures, with far-reaching consequences for ecosystems, climate stability, and human societies. Yet detecting and comparing such transitions across Earth-system model ensembles remains fragmented and inconsistent, hindering systematic assessment of tipping-point risks.

Here we present the first public release of the Tipping and Other Abrupt events Detector (TOAD v1.0), an open-source Python framework for detecting abrupt shifts in gridded Earth-system data. TOAD implements a modular three-stage pipeline: (1) grid-level abrupt shift detection (e.g. ASDETECT, EDGE), (2) spatio-temporal clustering of co-occurring changes in a unified space–time embedding (e.g. HDBSCAN, SpaceTimeDBSCAN), and (3) a novel spacetime consensus clustering stage that groups grid cells meeting a configurable spatial- and temporal-tolerance agreement criterion into connected regions. This identifies abrupt shifts consistent across ensemble members, variables, models, or method configurations, and quantifies agreement in transition timing. The detection and clustering stages are modular, allowing methods to be exchanged or user-defined. TOAD detects abrupt shifts rather than diagnosing tipping points: whether a detected shift reflects a forcing-driven threshold crossing, self-amplifying feedbacks, or irreversibility requires further, system-specific analysis. It therefore functions as a data-introspection tool that localises candidate transitions across spatial and temporal scales for subsequent, process-based study.

We demonstrate TOAD on a synthetic benchmark, domain models of the Antarctic Ice Sheet and the global terrestrial biosphere, and two Earth-system model cases: abrupt Arctic sea-ice loss and mixed-layer depth shifts in a multi-member ensemble of the North Atlantic Subpolar Gyre. Together, these examples illustrate how TOAD operates across diverse Earth-system components, demonstrating the required versatility for multi-model analyses such as the Tipping Points Modelling Intercomparison Project (TIPMIP).

## Software package
{% include figure image_path="https://raw.githubusercontent.com/tipmip-hub/toad/refs/heads/main/docs/source/resources/TOAD_pipeline.png" style="display:block;text-align:center;" alt="TOAD pipeline" caption="Overview of the TOAD analysis pipeline (from [Harteg et al., 2026](/publications/articles/harteg-2026 '/publications/articles/harteg-2026'))." %}

### Documentation
A comprehensive documentation, including guides for using TOAD in your own research, can be found [here](https://toad-docs.pages.dev).

### Source code
TOAD is under active development. To access the code or contribute to its development, check out TOAD's code repository on [Github](https://github.com/tipmip-hub/toad).

### Version archive
[Click here](https://doi.org/10.5281/zenodo.18316437) to access and download archived versions of the code.
