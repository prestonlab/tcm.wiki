# Fit data structures

Fitting a dataset involves a number of different parts that must be defined. Each part has a string label; this label must then be unpacked to get the necessary information. For example, an experiment might have a label `cfr` which is unpacked by `get_exp_info_cfrl.m` to get things like the path to the file holding data for that experiment.

* `experiment` - name of a dataset to be fitted. Generally includes a standard free recall data struct compatible with EMBAM. May also include a model of the semantic similarity of the presented items. If fitting multiple conditions from a study independently, then that would require defining multiple "experiments" pointing to different subsets of the data. See `get_exp_info_cfrl.m`.
* `model_type` - the name of a model variant to run. This sets switches that are different from continuous model parameters; for example, is context localist or distributed? It also defines the range of parameters to consider. See `model_features_cfrl.m` and `search_param_cfrl.m`.
* `fit` - points to a model type and determines where search data will be saved. There are various constraints on how the model type string is constructed so it will be parsed correctly. Fit can be whatever is easiest to remember; for example, after testing out possible features in a model, can define a fit called "full" that unpacks to a complex model type string like `tcm_dc_loc_cat_wikiw2v`.

Related data structures help organize the data referred to by the identifiers above:

* `info` - information about a fit for a specific experiment.
* `files` - files related to an experiment, including data structs and semantic similarity.
* `param_info` - vector struct that specifies the range to search for each free parameter.
* `fixed` - struct with a field for each parameter that is fixed during a search.
* `opt` - options for a given model. This is used to define qualitatively different models.
* `data` - standard EMBAM data struct. Data to fit should be in this format, and simulated data will be returned in a similar format.
* `simdef` - simulation definition. This packages all the information needed to run a search.

# Steps to analyze an experiment
These instructions are based on notes.md from svn+ssh://mortonne@rhino.psych.upenn.edu/home/svn/matlab/CMR_sims/branches/sem_likelihood_revisions/fr/TFRLTP. They are modified for analysis of CFR data.

## Prepare data for analysis
* prepare data. Get data subset to fit, strip out repeats and intrusions, clip the recall
  matrices for efficiency. Also, prepare semantic matrices for simulations. (`prep_data_cfrl.m`)
* arrange data information in standard format. (`get_exp_info_cfrl.m`)

## Prepare model settings
* define model variants. (`model_features_cfrl.m`)

## Define parameter searches
* define parameter ranges for searches. (`search_param_cfrl.m`)
* set options for the parameter search. (`search_opt_cfrl.m`)

## Simulation definitions

Simulation definition structs (referred to as `simdef`) collect various pieces of information needed to run a model fit, including experiment data to fit, a model type to run, and parameters to search over. After adding to the above files, call `sim_def_cfrl.m` to get a summary of the fit that will be run if you call `indiv_search_cfrl.m`. For example:

```matlab
simdef = sim_def_cfrl('cdcfr2', 'local_cat_wikiw2v');
```

This will return the settings used to run a fit of the "full" model with localist, category, and semantic units to the data from cdcfr2.

## Run replicated, individual searches
* run parameter searches for each model to test, for each individual
  subject (`submit_searches_cfrl.m`*)
* combine searches across replications to get the best parameters and
  corresponding fitness values (`load_rep_de_cfrl.m`*)
* run checks on the search to make sure it converged and the
  parameters look sensible (`explore_search_rep.m`,
  `explore_search_param.m`)
* propagate parameters from simpler models to nested models to ensure
  that more complex models always have as good or better fitness
  (`fix_complex_search.m`)
* check consistency between the c++ and matlab code
  (`check_fit_consistency.m`)

## Generate and analyze simulated data
* for each model and subject, run generative simulations to create
  synthetic data (`submit_tfrltp_indiv_best_params.m`)
* create semantic CRP bins based on the actual data, and save to the
  standard file for each semantic model and experiment
  (`run_sem_crp_bins.m`)
* create semantic CRPs for data and each model (`sem_stats_tfrltp.m`)
* calculate shifted distance factor for data and each model
  (`sem_shift_tfrltp.m`, `sem_pres_shift_tfrltp.m`)
* sync the model parameters and analysis results to Monolith
  (`sync_tcm.sh.m`)
* create table with parameters and stats (`model_comp_table_tfrltp.m`)
* update summary table with wAIC (manual; can use website to generate
  latex table)
* create non-semantic summary stat plots
  (`summary_stat_plots_tfrltp.m`)
* create semantic CRP plots (`sem_plots_tfrltp.m`)
* create shifted distance factor plots (`sem_shift_plots_tfrltp.m`)