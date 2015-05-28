# BosonTag

For use on xAOD jets!

## Using in RootCore package (EL::Algorithm)

Header include:
```
#include "JetSubStructureUtils/BosonTag.h"
```

Inside `execute()` call:
```
// load up the w-tagger
static JetSubStructureUtils::BosonTag WTagger("medium", "smooth", "$ROOTCOREBIN/data/JetSubStructureUtils/config_13TeV_20150528_Wtagging.dat", false, true, true);
static JetSubStructureUtils::BosonTag ZTagger("medium", "smooth", "$ROOTCOREBIN/data/JetSubStructureUtils/config_13TeV_20150528_Ztagging.dat", false, true, true);

isWTagged = WTagger.result(*jet);
isZTagged = ZTagger.result(*jet);
```

## Initializing the Tool

The constructor takes 6 different arguments. The defaults are bolded where appropriate.

variable | description | values
---------|-------------|--------
working point | see a recommendations file for the working points available | veryloose, loose, **medium**, tight
tagger algorithm | which tagger algorithm to run | **smooth**, run1
recommendations file | path to the recommendations file | ...
mass only | only apply a mass window cut for whichever tagger algorithm you choose | true, **false**
debug | enable debug output in case there are errors when trying to track down why you have more false tags | true, **false**
verbose | significant verbosity to understand what the hell the tagger is doing | true, **false**

### Tagger Algorithm

#### Smooth

The smooth tagging algorithm applies a mass window cut based on the jet pt using a first-order formula to calculate the mean mass value, and then create a window around this mean mass value for selecting jets.

```
float meanMassVal(0.0);
for(int i=0; i < 2; i++) meanMassVal += coefficients[i] * pow(jet.pt(), i);
bool pass = (meanMassVal - massWindow < jet.m())&(jet.m() < meanMassVal + massWindow);
```

and then (if not doing a `mass_only` tag) will apply a cut on `D2` either from below or above depending on what is configured in the recommendations file.

```
bool pass = (D2(jet) < d2CutVal && direction=="RIGHT")|(d2CutVal<D2(jet) && direction=="LEFT");
```

#### Run-1

*The Run-1 tagging algorithm is only applied on `CAMKT12BDRSMU100SMALLR30YCUT4` jets. The tool will return `false` for all other jets by default.*

A mass window is applied between 69 GeV and 107 GeV.

```
bool pass = (69. < jet.m()/1.e3 && jet.m()/1.e3 < 107.);
```

If we are not doing a `mass_only` tag, it will then apply a cut on the subjets moment balance (sqrt{y}_S)

```
bool pass = (sqrt(YFilt(jet)) > 0.45);
```

### Recommendations File

Two recommendations files are provided for WTagging and ZTagging. Look in [JetSubStructueUtils/data](https://github.com/kratsg/JetSubstructureTools/tree/master/JetSubStructureUtils/data) to see them.