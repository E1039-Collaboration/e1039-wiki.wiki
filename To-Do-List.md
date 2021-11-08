This page collects software-related tasks that are not mandatory at present but desired/wished to be resolved.
All mandatory tasks should be listed elsewhere, with timeline.
If you have any task candidate, you can add it to this list.
If you are interested in resolving any task, you can work on it or ask Kenichi about the detail.

# Technical Topics

* Test the effect of the chamber realization (on resolution and efficiency).
    * Put a typical number to see how the reconstructed track varies.
* Stop using SRecEvent (in kTracker).
    * Separate the reco. status to tracking and vertexing.
* Sort out the variables of the SQ interface classes.
    * SQHit::pos is needed?
* Set up the more-realistic target geometry, including more objects.
* Decide the standard way of obtaining the run number (in SubsysReco module)
    * `RUNNUMBER` in `recoConsts` or `SQRun::get_run_id()`?
* Factor out functions of kTracker into separated SubsysReco modules.
    * Functions that are useful for other analyses.
    * `EventReducer`?
    * Track finder.
    * Track fitter.
        * Drop the LEGACY type (``KalmanFitter'')??
    * `SQReco::enable_eval` is not in use?
    * Evaluation output?
    * Dependence on the order of detector IDs
* Remove from `Fun4Sim.C` the parameters that are rarely changed from their default value.
    * The parameters for `PHG4Reco`.
    * A proper default value of `collimator_pos_z` in `G4_Beamline.C`, instead of `target_coil_pos_z - 302.36` in `Fun4Sim.C`.
* Establish the method of handling the in-time window.
    * At present, each hit info (SQHit in E1039 and SRawEvent in E906) is given a flag variable.  The flag is set when decoded.
    * E1039 had better set up a separated storage (like MySQL DB) to hold the in-time window.
* Improve `TruthNodeMaker`.
    * The true-reco. track matching in it (which sets `SQTrack::get_rec_track_id()`) does not work, just because it is registered before `SQReco` in `Fun4Sim.C`.
    * Other methods of the track matching should be implemented as options.
* Document a good amount of the data variables for E1039 analyzers who are not familiar with the E906 data structure.
    * https://github.com/E1039-Collaboration/e1039-wiki/wiki/data-variables
    * https://github.com/E1039-Collaboration/e1039-wiki/wiki/event-reconstruction

# Physics Topics

1. Study the method of the BG TSSA correction
    * Suppose we use the mass side bands (ex: 1.5-2.5 & 4.0-5.0 GeV) to estimate and correct the BG TSSA.
    * Generate and reconstruct J/psi, psi' and D-Y.
    * Assume an arbitrary size of TSSA to each process based on the truth kinematics.
    * Try to carry out the BG correction and extract the assumed size of J/psi TSSA.
1. Study the dependence of the measurement inefficiency on the beam intensity and the muon hit position
    * Suppose the inefficiency in our measurement will be cancelled out in TSSA (between spin up and down).
    * Generate and reconstruct J/psi
    * Give an arbitrary size of inefficiency as the event weight, as functions of the beam intensity and the muon hit position.
      The beam intensity can be assigned to each event at random.
    * Compare the truth value of J/psi TSSA (which you assume based on the truth kinematics) and the reco. value.
1. Study the effect of background hits
    * The hit embedding method will be available soon.
    * Great if many people test it.
1. Estimate the anticipated statistical uncertainty of the J/psi TSSA using the E906 legacy generator.
    * The estimate using PYTHIA8 exists.
    * The use of the E906 legacy generator is a good crosscheck, since the J/psi production in PYTHIA8 is not necessarily accurate. 



