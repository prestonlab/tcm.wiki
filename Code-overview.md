In the CFR code, and for some other projects, model type strings specify different model variants. The name, along with the various scripts described below, completely specifies what is involved with a given variant. For example, the range of allowable parameters, which parameters are fixed, and different features that are not encoded by parameters (for example, is context distributed or local?).

The main code for analysis of catFR data is (I think) in: rhino.psych.upenn.edu/home/svn/CMR_sims/branches/distrib_context/fr/CFR

That's the only branch with local, uncommitted changes in my home directory on ACCRE. It also has subdirectories that aren't in other branches.

A simulation is defined by a number of things, stored in different locations. To run a new simulation, you may need to edit some of these files:

* `ga_param_catFR.m` (model_type) - defines parameter ranges to search.
* `fixed_param_cfr.m` (model_type) - defines additional parameters that are fixed (often based on a previous search). Individual subject searches are defined by manually entering group-level best-fitting parameters here, and setting ranges in `ga_param_catfr.m.`.
* `get_model_features.m` (model_type) - defines qualitative parameters.
* `get_fsim_catFR.m` (model_type, experiment) - defines the simulation code to run.
* `get_analyses_catFR.m` (experiment) - defines analyses to run on actual or simulated data.

Model definition:

* `ga_param_catFR.m` - specifies parameter ranges to search over. This is the best place to look for notes on specific model types, in addition to `get_model_features.m`.
* `get_model_features.m` - given a model type, return model "features" (AKA options) that code things that are qualitative rather than quantitative.
* `complete_param_catFR.m` - given minimal parameters, completes things like default parameters and derived parameters, to return a struct that is ready for running a simulation.
* `run_catFR_dist.m` - given a complete parameter struct and a data struct, run a full analysis of a free recall experiment using CMR with distributed context representations.

Running parameter searches:

* `ga_opt_catFR.m` - option sets for running different genetic algorithm searches. Used for different phases of searches, like initial, broad searches and later, more exhaustive searchers.
* `run_ga_catFR.m` - runs a parameter search for one model type, based on a given experiment (which defines both a paradigm and a set of summary statistics).
* `get_analyses_catFR.m` - high-level function that defines summary statistics to run on some experiment to evaluate the fit of a model.
* `stats_catFR.m` - defines a large set of summary statistics that are specific to catFR.
* `eval_catFR.m` - given a parameter vector (generally produced by a search algorithm), create complete parameters, run a simulation, calculate summary statistics, and evaluate overall fitness.
* `run_catFR.m` - given complete parameters and data or a path to a MAT-file, run a simulation and return a data struct of simulated data.

Running simulations using best-fitting parameters:

* `run_catFR_best_params.m` - given a file with search results, run simulations of a model in a given experiment. Can either just generate simulated data, or also calculate summary statistics and fitness. May also manually change individual parameters from the best-fitting ones, in order to explore different options and parameters.
* `submit_best_catFR.m` - control panel function for running simulations based on fitted models.