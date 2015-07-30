
### Context Sensitive Commands

For most cmdlets you never never had to identify the target of the operation.

For example in the example below there are no shapes identified. The operation works against the currently selected shape

	Set-VisioShapeText "Hello World"

Another example below shows that a new page is created - and it will be created in the currently active document.

	New-VisioPage


### Overriding Context Sensitivity

Context sensitive cmdlets make it simpler to automate Visio interactively, however sometimes you don't care about that and what to specify the targets explicitly. 

For that reason many cmdlets have parameters that let you specify exactly which Document, Page, or Shape you want to target. These will be visible as the following parameters on a number of cmdlets.

* -Documents
* -Pages
* -Shapes

In the example above we wrote:

	Set-VisioShapeText "Hello World"

We could have also written:

	Set-VisioShapeText "Hello World" -Shapes $shape

Which would have accomplished the same thing.
