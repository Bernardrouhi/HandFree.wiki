## Installation 

- Download the latest zip file from *"Tags"* page.
- Extract the zip file and copy the **"HandsFree"** folder and past it into Maya **"scripts"** folder `~/Documents/maya/[VERSION]/scripts/`.
- Launch the Maya.
- In **"Script Editor"** window **"python"** languge type:

### Edit Mode

```python
import HandFree.main as HF
HF_APP = HF.launchHandFree(projectfile="", edit=True)
```

> **Note:** Edit mode gives ability to the users to edit/save the project file.

### View Mode

```python
import HandFree.main as HF
HF_APP = HF.launchHandFree(projectfile="D:\projects\Sample\SampleProject.hfp", edit=False)
```

> **Note:** View mode take away ability of editing/saving the project file.
