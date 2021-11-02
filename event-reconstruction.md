# Variables and Methods of Event Reconstruction

This page overviews the variables of tracks and dimuons that are reconstructed by kTracker.
The variables are stored in [SRecEvent](https://github.com/E1039-Collaboration/e1039-core/blob/master/packages/reco/interface/SRecEvent.h).
The exact definition of the variables should be found in [the source code](https://github.com/E1039-Collaboration/e1039-core/tree/master/packages/reco/ktracker).

## Track

| Variable | Meaning |
|---|---|
| charge | +1 for &mu;<sup>+</sup> and -1 for &mu;<sup>-</sup>. |
| num_hits | The number of drift-chamber hits associated with this track. |
| chisq          | &chi;<sup>2</sup> of track fitting with drift-chamber hits. |
| chisq_target   |  |
| chisq_dump     |  |
| chsiq_upstream |  |
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |

## Dimuon

| Variable | Meaning |
|---|---|
| pos | The initial position of dimuon |
| mom | The initial momentum of dimuon |
| mom_pos | The initial momentum of &mu;<sup>+</sup> |
| mom_neg | The initial momentum of &mu;<sup>-</sup> |
|  |  |
|  |  |
|  |  |
|  |  |

## Reference

* [DocDB 1283](https://seaquest-docdb.fnal.gov/cgi-bin/sso/ShowDocument?docid=1283)
* Sec. 4.2 of Kei's PhD thesis