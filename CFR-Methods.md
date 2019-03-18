This page is for recording methods notes for the CFR paper.

# EEG Data

## CFR

EEG patterns taken from ACCRE under: /scratch/polynlab/mortonnw/catFR_a2 (short for category free recall–analysis 2). 

I used the export_pattern.m tool from Aperture to produce a directory with the `psz_abs_emc_sh_rt_t2` patterns, in: /scratch/polynlab/mortonnw/catFR_a2/export/study_patterns.

## CDCFR2

The correct set of patterns to use here is not obvious, as the main analysis used independent classification analyses on each of the electrodes and then averaged within areas. For now, using the `psz_rt_rpost_beta` patterns in /scratch/polynlab/mortonnw/cdcatfr2_ica2, which are averaged over right posterior electrodes and only have beta-band power.
