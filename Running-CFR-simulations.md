# Basic fitting

First, define a fit for an experiment by modifying the functions referenced by sim_def_cfrl.m. The main simulations so far use experiments 'cfr' and 'cdcfr2', with the fit 'full_wikiw2v'.

For example, to run a quick parameter search for all subjects:

```matlab
res = indiv_search_cfrl('cdcfr2', 'full_wikiw2v', 'search_type', 'de_fast', 'n_workers', 6);
```

This gives a basic output of results. It's useful to "unpack" these results to collect all the information needed to run a simulation.

```matlab
[res_file, stats] = save_search_cfrl(res, 'cdcfr2', 'full_wikiw2v');
```
