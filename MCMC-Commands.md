**Running MCMC in SS**

Copy and paste all model output files into new mcmc/ directory. Change starter file to reduce output to screen using:

        0       # DOS display detail: 0,1,2

***Commands used in 2017:***

        ss3 -mcmc 12000000 -mcsave 10000 -mcseed 36519
        ss3 -mceval

Commands used for "2018.18_temporary_base" and “2018.19_add_2017_tv_select” models just to get some MCMC results:

        ss3 -mcmc 12000 -mcsave 10 -mcseed 36519
        ss3 -mceval

Where that seed is the ADMB default. Allan used -mcseed 5242 but there's no reason why that seed is better than any other.

The 12 million samples saving 1 in every 10 thousand results in 1200 samples saved.

These values are then been combined with starter.ss values of

        201     # MCMC burn-in
        1       # MCMC thinning interval

which will remove the first 201 samples of the 1200 saved (which corresponds to the first 2.01 million in the chain of 12 million) and result in 999 samples reported in the posteriors.sso file.

***Commands for 2018:***

        ss3 -mcmc 24000000 -mcsave 10000 -mcseed 36519
        ss3 -mceval

The 24 million samples saving 1 in every 10 thousand results in 2400 samples saved.
These values are then been combined with starter.ss values of

        400     # MCMC burn-in
        1       # MCMC thinning interval

to get 2000 total samples.

Ran a second chain in 2018 with alternative seed to compare multi-chain convergence diagnostics

        ss3 -mcmc 24000000 -mcsave 10000 -mcseed 89041
        ss3 -mceval

Note: changing value in starter file to "0 # run display detail (0,1,2)" may
speed up the MCMC a tiny bit.

***Commands for 2019:***

        ss3 -mcmc 24000000 -mcsave 10000 -mcseed 36519
        ss3 -mceval

The 24 million samples saving 1 in every 10 thousand results in 2400 samples saved.
These values are then been combined with starter.ss values of

        400     # MCMC burn-in
        1       # MCMC thinning interval

to get 2000 total samples.

Ran a second chain in 2019 with alternative seed to compare multi-chain convergence diagnostics

        ss3 -mcmc 24000000 -mcsave 10000 -mcseed 91438
        ss3 -mceval

Once the MCMC has finished, copy all the files into a new **mcmc/** folder, run **clean.bat** and run **ss3.exe** to generate the MPD results.
