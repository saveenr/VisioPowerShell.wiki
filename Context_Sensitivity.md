
### Context Sensitive Commands

Notice that in these commands, we never had to identify the target of the operation.

For example, we didn't have to saw which document to load the stencil into - VisioPS will simply use the currently active document

Likewise we didn't have to identify which page to put the shape on, VisioPS will assume the currently active page

When we called Set-VisioText text at the end we didn't specify which shapes to target, VisioPS will automatically target the currently selected shapes

### Overriding Context Sensitivity

Context sensitive cmdlets make it simpler to automate Visio interactively, however sometimes you don't care about that and what to specify the targets explicitly. For that reason many cmdlets have parameters that let you specify exactly which Document, Page, or Shape you want to target. These will be visible as the following parameters on a number of cmdlets.

* -Documents
*	-Pages
*	-Shapes

In the example above we wrote:

	Set-VisioText "Hello World"

We could have also written:

	Set-VisioText "Hello World" -Shapes $shape
Which would have accomplished the same thing.
