This page is for recording methods notes for the CFR paper.

# Model definition

## CFR

* `tcm/exp/cfrl/prep_data_cfr.m` - Create a standardized data struct based on a copy of the behavioral data. Also prepare semantics information for plugging into the model. [Would be better as a live script; can also call the following to set that up at the same time]
* `tcm/exp/cfrl/create_sem_crp_bins.m` - Create standard bins to split of item pairs by their degree of semantic similarity.
* `tcm/exp/cfrl/run_tcm_cfrl.m` - Contains commands to run parameter fits on the cluster.
* `tcm/exp/cfrl/run_cfr_analysis.m` - Basically everything else. 

Can split these high-level scripts into multiple Live Scripts:
  * data prep. This allows for basic visualization things to be documented along the way (for example, displaying the similarity matrix for the pool after it's constructed).
  * creating plots for each individual fit
  * model comparison statistics, table creation, etc.
  * encoding dynamics
  * context and EEG decoding with noise matching
  * analysis of category evidence for both model and EEG (train position, SCE)

# EEG Data

## CFR

EEG patterns taken from ACCRE under: /scratch/polynlab/mortonnw/catFR_a2 (short for category free recall–analysis 2). 

I used the export_pattern.m tool from Aperture to produce a directory with the `psz_abs_emc_sh_rt_t2` patterns, in: /scratch/polynlab/mortonnw/catFR_a2/export/study_patterns.

## CDCFR2

The correct set of patterns to use here is not obvious, as the main analysis used independent classification analyses on each of the electrodes and then averaged within areas. For now, using the `psz_rt_rpost_beta` patterns in /scratch/polynlab/mortonnw/cdcatfr2_ica2, which are averaged over right posterior electrodes and only have beta-band power.
