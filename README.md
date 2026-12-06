# IHSN Battery End-of-Life Risk

This repository accompanies the manuscript *Propagation of charge measurement errors to battery end-of-life probabilities and alarms*.

The study examines how errors in recorded charge current and timing affect battery monitoring when recent discharge measurements are missing. Paired experiments trace those errors through capacity reconstruction, the predicted probability of reaching end of life within 200 cycles, and the alarm decision. The principal measurement analysis uses held-out June MATR cells and an external Sandia cohort. It compares IHSN with a matched gated recurrent unit using the same observation windows and fixed model weights.

## Availability after acceptance

The analysis code, experiment protocols, trained model checkpoints, and shareable derived results will be released in this repository after the manuscript is accepted for publication.

Original datasets are available through their respective providers under their access and reuse terms.

## Data sources

| Dataset | Role in the study | Source |
| --- | --- | --- |
| MATR | Model development and held-out measurement evaluation | [Toyota Research Institute fast-charging dataset](https://data.matr.io/1/projects/5c48dd2bc625d700019f3204) |
| HUST | Source model training and validation | [Mendeley Data, version 2](https://doi.org/10.17632/nsc7hnsg4s.2) |
| KIT | Source model training and validation | [RADAR4KIT, version 2 result data](https://doi.org/10.35097/1969) |
| Tongji NCA | Source model training and validation | [Zenodo, Dataset 1](https://doi.org/10.5281/zenodo.6405084) |
| UNIBO | Source model training and validation | [UNIBO Powertools Dataset](https://doi.org/10.17632/n6xg5fzsbv.1) |
| Stanford–TRI | External evaluation in the capacity recovery experiments | [Toyota Research Institute battery formation and aging dataset](https://data.matr.io/8/) |
| Sandia | External measurement evaluation on NMC and NCA cells | [Battery Archive study page](https://batteryarchive.org/snl_study.html) and [Preger et al. (2020)](https://doi.org/10.1149/1945-7111/abae37) |

Battery Archive provided access to the Sandia cycling data. Access to the original files can be requested through the archive. [Battery Archive data access FAQ](https://batteryarchive.org/faq.html)
