# List and Meaning of Data Variables

This page is to accumulate the knowledge on the data variables of E906 and E1039.
The similar information accumulated during E906 can be found on the UMich E906 TWiki page; http://twiki.npl.illinois.edu/bin/view/E906/TableStructure .
That should be imported to this page time-by-time.

The data structure is definded as C++ classes in the following repositories.  You are expected to look into them to find a complete list of the variables.  The table below shows the specific class/function for each type of data.

|       | Repository | Event | Detector Hit | Beam | Scaler |
|-------|------------|-------|--------------|------|--------|
| E1039 | [e1039-core/interface_main](https://github.com/E1039-Collaboration/e1039-core/tree/master/interface_main) | SQEvent   | SQHitVector | n/a | n/a |
| E906  | [seaquest-ktracker](https://cdcvs.fnal.gov/redmine/projects/seaquest-ktracker/repository)                 | SRawEvent | SRawEvent   | n/a | n/a |


## Spectrometer Info (Main DAQ)

### Event Info: `SQEvent` & `SRawEvent`

* Turn ID and RF ID  
    t.b.w.
* QIE presum: `SQEvent::get_qie_presum(i)`  
    Never used.  Explained in DocDB ????.
* QIE trigger count: `SQEvent::get_qie_trigger_count()`  
    Never used.  Explained in DocDB ????.
* RF intensity: `SQEvent::get_qie_rf_intensity(i)` in E1039 & `SRawEvent::fIntensity[16]` in E906  
    It is proportional to the number of protons.
    The coefficient varies with time/run, but you can use "1 QIE count = 30 protons" in rough estimate.qie_rf_intensity stores the raw ADC counts of RF-bucket intensities measured by the Cherenkov beam counter.
    It has 33 elements (RF-16...RF+16), where RF+00 corresponds to the triggered RF bucket.
    RF+01/RF-01 corresponds to the next/previous RF bucket.
* Trigger:
    * An event can be fired by many triggers. To get the triggers fired : `SQEvent::get_trigger()`
    * Return is an integer.
    * Convert the decimal to binary to get the bit stream. Each resultant bit is assigned to a trigger.
    * Check [`get_trigger(SQEvent::TrigerMask)`](https://github.com/E1039-Collaboration/e1039-core/blob/master/interface_main/SQEvent.h#L69-L70) to see if a particular trigger is fired in the event considered.    
    * Check [`TrigerMask`](https://github.com/E1039-Collaboration/e1039-core/blob/master/interface_main/SQEvent.h#L21-L31) for the trigger assignment.

### MC Event Info: `SQMCEvent`

* Event weight: `SQMCEvent::get_weight()`
    * The PYTHIA8 generator (`PHPythia8`) doesn't make use of it and thus it is always 1.
    * The E906 generator (`SQPrimaryParticleGen`) sets it to "cross section * luminosity".
        You have to count up the event yield with the event weight, e.g. the contents of a histogram bin have to be the sum of event weights.
    * When you are interested in the absolute yield, you normalize the (weighted) event yield by the simulated luminosity, where the simulated luminosity per job (=DST) is provided by `PHGenIntegral`.
        The normalized (weighted) event yield means the differential cross section of the bin.
        You could multiply it by a value of anticipated luminosity (like per one week, one month, etc.) to obtain the anticipated yield in the bin.

### Hit Into: `SQHit`

## Beam Info (Beam DAQ)

* Detector and readout: [DocDB 537](https://seaquest-docdb.fnal.gov/cgi-bin/sso/ShowDocument?docid=537)
* Live PoT: [DocDB1212](https://seaquest-docdb.fnal.gov/cgi-bin/sso/ShowDocument?docid=1212)
* Intensity:Chamber (Drift?) intensity interms of QIE unit. (Question from Abi: How it is different from RF+00? Is it collection of all RF buckets QIE that falls into the drift time (600 ns) ?
* Intensity_p:
* PotPerQie: 
## Scaler Info (Scaler DAQ)