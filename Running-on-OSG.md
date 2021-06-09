To submit jobs to clas12 OSG, use the [submission portal](https://gemc.jlab.org/web_interface/type1.html) for Generators

Then you must set the submission options 
* Configuration --> the run period you need to simulate, should correspond to the DST data. The submitter is currently responsible for making sure the correct beam energy and current are supplied.
* Magnetic Fields --> choose from allowed option for your chosen Configuration (run period). The submitter is currently responsible for making sure they produce the appropriate amounts of the different field settings.
* Generator --> choose clas12-elSpectro of course!
* Generator Options --> 
* * Here you must give the specific script you wish to run (See below for standard scripts) e.g. MesonEx_p2pi_Flat_s_give_t_M2pi.C
* * --ebeam ENERGY  e.g. --ebeam 10.6
* * --ft  i.e. restricts scattered electron to within ft acceptance 2<&theta;<5 and 0.4< E<sub>e<\sub>' <6 GeV
* * --min_e_th e.g. --min_e_th 8 i.e. set minimum angle for scattered electron to 8 degrees
* *  --tarPos e.g. --tarPos -3 i.e. set centre target vertex position to -3 cm , note this is default so will be set to -3 if argument ommited
* * --tarLength e.g. --tarLength 10. i.e. set target cell length to 10cm, note 5cm is default so will be set to 5cm if this argument is ommited.

** e + p -> e' + p' + &pi;<sup>+</sup> + &pi;<sup>-</sup>**
