
### Context Sensitive Commands

For most Visio PowerShell cmdlets you never need to identify the target of the operation.

For example, in the example below there are no shapes identified. The cmdlet works against the currently selected shape(s). If no shapes are selected, then nothing happens.

	Set-VisioShapeText "Hello World"

The example below shows that a new page is created in the currently active document.

	New-VisioPage

### Overriding Context Sensitivity

Context sensitive cmdlets simplify automating Visio, but sometimes it is easier to specify the targets explicitly. 

For that reason many cmdlets have parameters that let you specify exactly which Document, Page, or Shape you want to target. These will be visible as the following parameters on a number of cmdlets.

* **-Documents**
* **-Pages**
* **-Shapes**

Previously we wrote:

	Set-VisioShapeText "Hello World"

We could have also targetting specific shapes via the **-Shapes** parameter:

	Set-VisioShapeText "Hello World" -Shapes $shape

