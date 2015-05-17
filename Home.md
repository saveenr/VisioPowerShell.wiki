# Visio PowerShell

Visio PowerShell module (aka VisioPS) is a PowerShell module that simplifies automating tasks with Visio 2010 and above.  


## Demo Video
I gave a demonstration about PowerShell and Visio at the the PowerShell Summit 2014. It's a good way to see how this module works and what you can do with it. Also you'll likely learn something about Visio.

https://vimeo.com/94408016

## What you'll like

### Performance
Whenever possible this module communicates and controls Visio using high-performance techniques.

### PowerShell-Friendly
This isn't just some object-model wrapper on top of Visio. It was designed from the beginning to work in a way that makes it convenient for PowerShell users.


## Install it!
* The Installer is here: http://visioautomation.codeplex.com/releases
* Click on the MSI to start the installation.
* VisioPS will be placed in here:

```	
<MyDocuments>/Windows PowerShell/Modules/Visio
```

##Getting Started


Let's cover a simple example that illustrates a lot about how to use VisioPS. First Start PowerShell

Then import the module

	Import-Module Visio

Now create a new Visio Application

	New-VisioApplication

By default an application has no documents, so we create one

	New-VisioDocument


A new Visio document always has a single page so we don't have to create a page manually


Typically Visio documents are drawn by dropping Masters from Stencils.  So let's start by loading the Basic Shapes stencil

	$basic_u = Open-VisioDocument basic_u.vss

And now find the master we are interested in which is called "Rectangle"

	$master = Get-VisioMaster "Rectangle" $basic_u

And now we create a shape using the Rectangle master

	$shape = New-VisioShape $master 3,3


Now let's set the text of the shape

	Set-VisioText "Hello World"

## The Full Hello World Script

The full script looks like this

	Import-Module Visio
	
	New-VisioDocument
	
	$basic_u = Open-VisioDocument basic_u.vss
	$master = Get-VisioMaster "Rectangle" $basic_u
	$shape = New-VisioShape $master 3,3
	
	Set-VisioText "Hello World"


## Context Sensitive Commands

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


### Finding All the Visio Commands
There are a lot of commands :-) To see a list of them use the Get-Command cmdlet as shown below

	Get-Command -Module Visio | Select Name
Output:

	Name                                                                                               
	----                                                                                               
	Close-VisioApplication                                                                             
	Close-VisioDocument                                                                                
	Close-VisioMaster                                                                                  
	Copy-VisioPage                                                                                     
	Copy-VisioShape                                                                                    
	Export-VisioPage                                                                                   
	Export-VisioSelectionAsXHTML                                                                       
	Format-VisioShape                                                                                  
	Format-VisioText                                                                                   
	Get-VisioApplication                                                                               
	Get-VisioClient                                                                                    
	Get-VisioConnectionPoint                                                                           
	Get-VisioControl                                                                                   
	Get-VisioCustomProperty                                                                            
	Get-VisioDirectedEdge                                                                              
	Get-VisioDocument                                                                                  
	Get-VisioLayer                                                                                     
	Get-VisioMaster                                                                                    
	Get-VisioPage                                                                                      
	Get-VisioPageCell                                                                                  
	Get-VisioShape                                                                                     
	Get-VisioShapeCell                                                                                 
	Get-VisioText                                                                                      
	Get-VisioUserDefinedCell                                                                           
	Import-VisioModel                                                                                  
	New-VisioApplication                                                                               
	New-VisioAreaChart                                                                                 
	New-VisioBarChart                                                                                  
	New-VisioBezier                                                                                    
	New-VisioConnection                                                                                
	New-VisioControl                                                                                   
	New-VisioDirectedGraph                                                                             
	New-VisioDocument                                                                                  
	New-VisioGridLayout                                                                                
	New-VisioGroup                                                                                     
	New-VisioLine                                                                                      
	New-VisioMaster                                                                                    
	New-VisioNURBS                                                                                     
	New-VisioOrgChart                                                                                  
	New-VisioOval                                                                                      
	New-VisioPage                                                                                      
	New-VisioPieChart                                                                                  
	New-VisioPolyLine                                                                                  
	New-VisioRectangle                                                                                 
	New-VisioShape                                                                                     
	Open-VisioDocument                                                                                 
	Open-VisioMaster                                                                                   
	Out-Visio                                                                                          
	Redo-Visio                                                                                         
	Remove-VisioControl                                                                                
	Remove-VisioCustomProperty                                                                         
	Remove-VisioGroup                                                                                  
	Remove-VisioPage                                                                                   
	Remove-VisioShape                                                                                  
	Remove-VisioUserDefinedCell                                                                        
	Resize-VisioPage                                                                                   
	Save-VisioDocument                                                                                 
	Select-VisioShape                                                                                  
	Set-VisioCustomProperty                                                                            
	Set-VisioDocument                                                                                  
	Set-VisioPage                                                                                      
	Set-VisioPageCell                                                                                  
	Set-VisioPageLayout                                                                                
	Set-VisioShapeCell                                                                                 
	Set-VisioShapeSheet                                                                                
	Set-VisioText                                                                                      
	Set-VisioUserDefinedCell                                                                           
	Set-VisioWindowSize                                                                                
	Set-VisioZoom                                                                                      
	Test-VisioApplication                                                                              
	Test-VisioDocument                                                                                 
	Test-VisioSelectedShapes                                                                           
	Undo-Visio              

This output is ordered by Verb, it might be useful for you to organize by Noun as shown below

	Get-Command -Module Visio | Sort-Object Noun | Select Name

Getting Help for a Cmdlet

Get-Help allows you to find basic information about the syntax for each cmdlet

	Get-Help Set-VisioText

Output:

	NAME
	    Set-VisioText
	    
	SYNTAX
	    Set-VisioText [-Text] <string[]> [-Shapes <Shape[]>]  [<CommonParameters>]
	    
	
	ALIASES
	    None
	    
	
	REMARKS
	    None

### Troubleshooting with the -Verbose flag
If you are having trouble with the cmdlets, please do use the –Verbose flag. Most of the cmdlets will show additional information that will help you understand what is happening.
