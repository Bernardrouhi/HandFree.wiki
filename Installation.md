## Installation 

- Download the latest zip file from *"Tags"* page.
- Extract the zip file and copy the **"HandsFree"** folder and past it into Maya **"scripts"** folder `~/Documents/maya/[VERSION]/scripts/`.
- Launch the Maya.
- In **"Script Editor"** window **"python"** languge type:

### Edit Mode

```python
import HandsFree.main as main
hfp_file = "D:\projects\MyProject.hfp"
app = main.editMode(hfp_path=hfp_file)
app.show()
```

> **Note:** Edit mode gives ability to the users to edit/save the project file.

### View Mode

```python
import HandsFree.main as main
hfp_file = "D:\projects\MyProject.hfp"
app = main.viewMode(hfp_path=hfp_file)
app.show()
```

> **Note:** View mode take away ability of editing/saving the project file.
