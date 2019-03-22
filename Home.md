Welcome to the sdlTracking wiki!
***
[TOC]
***

# Standalone setup
## Making input data
### CMSSW_10_4_X from scratch to trackingNtuple
We begin with the latest Phase-2 TDR variant, used for MTD TDR. The detector setup is 

# Fireworks notes
For display of correct geometry, go to the release that was used to generate the data files and make a reco geometry dump.
- For CMSSW_10_4_X we use D35 geometry
```
cmsRun $CMSSW_RELEASE_BASE/src/Fireworks/Geometry/python/dumpRecoGeometry_cfg.py tag=2023 version=D35
```

Then pass this geometry file to cmsShow with the ```-g``` argument