This page collects software-related tasks that are not mandatory at present but desired/wished to be resolved.
All mandatory tasks should be listed elsewhere, with timeline.

* Stop using SRecEvent (in kTracker).
* Set up the more-realistic target geometry, including more objects.
* Factor out functions of kTracker into separated SubsysReco modules.
    * Functions that are useful for other analyses.
* Remove from `Fun4Sim.C` the parameters that are rarely changed from their default value.
* Make a variable for the position of the collimator.
    * Instead of `target_coil_pos_z - 302.36` in `Fun4Sim.C`.
