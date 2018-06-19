There are a number of different function/script types, which have different versions for fitting different experiments, using different model variants, etc.

In the CFR code, and for some other projects, model type strings specify different model variants. The name, along with the various scripts described below, completely specifies what is involved with a given variant. For example, the range of allowable parameters, which parameters are fixed, and different features that are not encoded by parameters (for example, is context distributed or local?).

* `ga_opt_*.m` - option sets for running different genetic algorithm searches. Used for different phases of searches, like initial, broad searches and later, more exhaustive searchers. May also support differential evolution searching.
* `ga_param_*.m` - specifies parameter ranges to search over. May also specify fixed parameters.
