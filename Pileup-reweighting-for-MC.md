# How to create & use pileup weights

## Context

MC events are generated with a certain "true" pileup distribution (pileup = overlapping pp collisions). This may be uniform over some range, or 0, or one value. In a given simulated event however, the number of pileup will not necessarily be **exactly** that value (except for the case of 0PU). Instead, this original number (known as the _**number of true interactions**_) is used as the mean of a Poisson distribution, and a random number is drawn according to that distribution, and this number will be the number of PU in _that_ specific event (known as just **nPU** or similar). If you plotted that value for lots of MC events, it will look like a Poisson distribution (if the # true interactions was one value).

(In CMSSW, this is stored in MiniAOD in a PileupSummaryInfo object: http://cmsdoxygen.web.cern.ch/cmsdoxygen/CMSSW_9_4_1/doc/html/d3/d93/classPileUpSummaryInfo_1_1PileUpSummaryInfo.html)

Now, the MC is generated with a reasonable idea of the pileup, but when we take data we instead get a different distribution depending on beam conditions, instantaneous luminosity, etc. Since analyses can be dependent on pileup, if an analyst wants to compare data & MC, they should "reweight" their MC events such that the pileup matches that in data.

Thus, an analysis needs:

1) histograms of data & MC pileup distributions
2) some way of using them to reweight events in the analysis

These will now be covered. Note that step 1 is not necessary for every analyst - typically with new data one person creates it and commits it to the repo for everyone else to use.

### Creating the input histograms

The data and MC histograms are created separately.

#### Data histogram

Do:

```
pileupCalc.py -i MyAnalysisJSON.txt \
--inputLumiJSON PileupJSON.txt \
--calcMode true \
--minBiasXsec 69200 \
--maxPileupBin 100 \
--numPileupBins 100 \
MyDataPileupHistogram.root
```

where:

- `MyAnalysisJSON.txt` is the Lumi JSON (e.g. Golden JSON)
- `PileupJSON.txt` is the pileup JSON (as announced on Physics Validation HyperNews), e.g. ``/afs/cern.ch/cms/CAF/CMSCOMM/COMM_DQM/certification/Collisions17/13TeV/PileUp/pileup_latest.txt`
- 69200 is the total inelastic cross-section in ub (use 69400 for 2012, should check this)
- You should set the binning to match the MC histogram.

#### MC histogram

For MC, since we used the `--calcMode true` in the data, we must therefore compare to the number of **true** interactions in the MC (not the reconstructed).
The `MCPileupReweight` module (see below) expects the MC histogram to have a certain name and be in a certain directory.
There are 2 ways to generate the MC distribution.

1) Use `scripts/makeMCPileupHist.py` in conjunction with the official PU mixing python config

e.g. SimGeneral.MixingModule.mix_2017_25ns_WinterMC_PUScenarioV1_PoissonOOTPU_cfi

2) Use `examples/MakePileupHistMC.xml` to make the necessary hist from your sample.

This is necessary in 94X MC, as the distribution may have spikes at 0 or other values, and a glutton of vertices at 75-100.

Therefore, the user should run over MC once with just this module. The output file will assumed to be called `MyMCPileupHistogram.root`.

### Using the input histograms in your analysis

The `MCPileupReweight` module does all the reweighting for you.
When including it, you should also include the following in your XMl config:

```xml
<Item Name="pileup_directory_data" Value=/path/to/MyDataPileupHistogram.root />
<Item Name="pileup_directory" Value=/path/to/MyMCPileupHistogram.root />
```

Then, in your main analysis `process()` method, remember to call the `process()` method of your `MCPileupReweight` object. This will automatically multiple the event weight by the pileup weight, and also store the pileup weight in the output tree for later inspection.

Then you can just use `event.weight` when filling histograms, etc as per usual.

**Important** if you are using a `CommonModules` object then pileup reweighting is **by default on** for MC events. So don't do it twice! To turn it off, use the `CommonModules::disable_mcpileupreweight()` method.

## Useful links

https://twiki.cern.ch/twiki/bin/view/CMS/PileupJSONFileforData
