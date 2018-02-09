# Context

CMS produces a list of all runs & lumisections which are deemed "Good", i.e. the subdetectors were working, triggers firing, etc.
This information is contained in the so-called "Golden JSON". (Aside: there are other JSONs created, such as "Muon" which only requires the CSCs/RPCs/DTCs are working, and "DCS" which is a much looser selection of LS).

We produce data NTuples _without_ applying the Golden JSON (typically because we need NTuples before the final Golden JSON is released, and we don't want to miss any new runs/LS).
Thus, when analysing NTuples we need to somehow pass in the information in the Golden JSON.
Unfortunately, this must be passed in as a ROOT file.

# Creating

First, we need to output lumi info using the `brilcalc` tool, which is probably easiest done on LXPLUS. See http://cms-service-lumi.web.cern.ch/cms-service-lumi/brilwsdoc.html for install instructions.
Do:

```
brilcalc lumi \
--normtag /cvmfs/cms-bril.cern.ch/cms-lumi-pog/Normtags/normtag_BRIL.json \
-i /afs/cern.ch/cms/CAF/CMSCOMM/COMM_DQM/certification/Collisions17/13TeV/.../.../TheGoldenJson.txt \
--byls -o TempOut.csv
```

where the txt file is the Golden JSON path, and you should check which is the recommended normtag file.

Then to convert the CSV to a ROOT file, use the `scripts/myLumiCalc.py` script:

```
./myLumiCalc.py outfilename=MyLumiFile.root infilename=TempOut.csv
```

# Using
Thus, when running SFrame we need to pass in a ROOT file of good lumis.
In your XML config this will look like:

```xml
<Item Name="lumi_file" Value="/path/to/my/goldenJson.root"/> 
```

where the Name `lumi_file` must be used.

In your analysis module you then need a `LumiSelection` object, which we use to filter events in your module's `process()` method, e.g.

```cpp
if (event.isRealData) {
    if (!lumi_selection->passes(event)) return false;
}
```

**Note** if you are using a `CommonModules` object then lumi selection is **by default on** for data events. So no need to do it twice! To turn it off, use the `CommonModules::disable_lumisel()` method.

# Useful links

* Physics validation (announcement of JSONs) https://hypernews.cern.ch/HyperNews/CMS/get/physics-validation.html
* Data certification: https://hypernews.cern.ch/HyperNews/CMS/get/offline-dqm.html
* Lumi hypernews: https://hypernews.cern.ch/HyperNews/CMS/get/luminosity.html
* Manipulating JSONs: https://twiki.cern.ch/twiki/bin/view/CMSPublic/SWGuideGoodLumiSectionsJSONFile
* PdmV2017: https://twiki.cern.ch/twiki/bin/view/CMS/PdmV2017Analysis