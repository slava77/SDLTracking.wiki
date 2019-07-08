Welcome to the sdlTracking wiki!

## Standalone setup

## Reference data
Files on hadoop:
- 10-muon gun "MTD TDR" geometry
    - EDM inputs and reco files ```/store/user/slava77/CMSSW_10_4_0_patch1-orig/27411.0_TenMuExtendedE_0_200/```
    - tracking ntuple ```/store/user/slava77/CMSSW_10_4_0_patch1-tkNtuple/pass-e072c1a/27411.0_TenMuExtendedE_0_200/```


### Making input data
#### CMSSW_10_4_X from scratch to trackingNtuple
We begin with the latest Phase-2 TDR variant, used for MTD TDR. The detector setup is "D35".
A 10-muon gun sample can be made with 
```
runTheMatrix.py -l 27411.0 -w upgrade --command=" -n 10000 "
#add -t N to run in N threads
#add --dryRun or run with -j 0 first to edit the commands
#we really only need up to step2 (DIGI)
```

Then add the trackingNtuple 
```
# in CMSSW_10_4_0_patch1 with slava77:CMSSW_10_4_0_patch1/tkNtuple4micNtkLayout-pull26028-0a6f9ed-fixClusterTP
# build and the run this:
cmsRun cmsDriver.py step3  --conditions auto:phase2_realistic -n 10 --era Phase2C4_timing_layer_bar\
 --eventcontent FEVTDEBUGHLT,MINIAODSIM,DQM --runUnscheduled\
  -s RAW2DIGI,L1Reco,RECO:reconstruction_trackingOnly,VALIDATION:@trackingOnlyValidation,DQM:@trackingOnlyDQM\
 --datatier GEN-SIM-RECO,MINIAODSIM,DQMIO --geometry Extended2023D35\
 --customise Validation/RecoTrack/customiseTrackingNtuple.customiseTrackingNtuple \
--customise_command="process.trackingParticlesIntime.intimeOnly = False\nprocess.trackingNtuple.includeOOT = True\nprocess.trackingNtuple.keepEleSimHits = True\nprocess.trackingNtuple.saveSimHitsP3 = True\nprocess.trackingNtuple.addSeedCartesianCov = True\nprocess.trackingNtuple.simHitBySignificance = True\n"\
 -n -1  --filein  step2.root --lazy_download  --fileout file:step3.root  --nThreads 16 >& step3.log

```

In root, a calls like the following to get rechit info
```c++
t9 = new TChain("trackingNtuple/tree");
t9->Draw("sqrt(ph2_x**2+ph2_y**2):ph2_z", "ph2_subdet==5&&ph2_layer==6");
```
Will give something like the following from layers 1 to 6: [[images/rechit_rz_D35.png]]

## Fireworks notes
For display of correct geometry, go to the release that was used to generate the data files and make a reco geometry dump.
- For CMSSW_10_4_X we use D35 geometry
```
cmsRun $CMSSW_RELEASE_BASE/src/Fireworks/Geometry/python/dumpRecoGeometry_cfg.py tag=2023 version=D35
```

Then pass this geometry file to cmsShow with the ```-g``` argument