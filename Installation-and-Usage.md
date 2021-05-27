# Installation

This is a small set of instructions of how to install the script to your mission.

## 1. Download the script
Either clone this repository or download it as zip. Once you downloaded the script unpack it and renname the main directory to `freestylesNuclearBlast`. This directory should contain everything else (including `cfgFunction.hpp`).

## 2. Move the script directory into your mission
Now open your mission's directory and move or copy the `freestylesNuclearBlast` directory into it. 

## 3. Create `description.ext`
In your mission's directory (**not** inside `freestylesNuclearBlast`) create a file named `description.ext`. If you already have one skip this step.

## 4. Edit `CfgFunctions`
If your `description.ext` already contains a `CfgFunctions` class add this code inside of it:

```
#include "freestylesNuclearBlast\cfgFunctions.hpp"
```

If there is no `CfgFunctions` class or you just created `description.ext` in the previous step add this code to the file:

```
class CfgFunctions
{	
	#include "freestylesNuclearBlast\cfgFunctions.hpp"
};
```
