# Using the ShapeSheet

There are four useful cmdlets for examining and editing the ShapeSheets. Two cmdlets work on Shape objects and two cmdlets work on Page objects.

* Get-VisioShapeCell
* Set-VisioShapeCell
* Get-VisioPageCell
* Set-VisioPageCell

# Retrieving Cell Values

	Get-VisioShapeCell -Cell FillForegnd

	ShapeID FillForegnd                          
	------- -----------                          
	      4 THEMEGUARD(RGB(74,121,217))          
	      3 THEMEVAL()                           
	      2 THEMEGUARD(THEMEVAL("VariantColor6"))

Multiple values can be retrieved

	Get-VisioShapeCell -Cell FillForegnd,FillPattern

	ShapeID FillForegnd                           FillPattern
	------- -----------                           -----------
	      4 THEMEGUARD(RGB(74,121,217))           THEMEVAL() 
	      3 THEMEVAL()                            THEMEVAL() 
	      2 THEMEGUARD(THEMEVAL("VariantColor6")) THEMEVAL() 


With Get-VisioShapeCell you can also specify which shapes to look at via the -Shapes parameter, otherwise the active selection is used.

Below are examples of how to retrieve cell values with Get-VisioPageCell

	Get-VisioPageCell -Cell PageWidth,PageHeight

	ShapeID PageWidth PageHeight
	------- --------- ----------    
	      0 8.5 in    11 in

The Get-VIsioPageCell cmdlet always only works with the active page.

Both Get-VIsioPageCell and Get-VIsioPageCell by default return formulas for those cells. 

This is clear if you get the LocPinX amd LocPinY cells.

	Get-VisioShapeCell -Cell LocPinX,LocPinY

	ShapeID LocPinX    LocPinY
	------- -------    -------
	      4 Width*0.5  Height*0.5
	      3 Width*0.5  Height*0.5    
	      2 Width*0.5  Height*0.5

If want the results, use the -GetResults parameter.


	Get-VisioShapeCell LocPinX,LocPinY -GetResults

	ShapeID LocPinX    LocPinY   
	------- -------    -------   
	      4 0.5625 in. 0.5625 in.
	      3 0.3125 in. 0.6250 in.
	      2 0.6875 in. 0.5000 in.


By default the results are returned as strings. However, this can be controlled with the -ResultType parameter which supports these values: Double, Integer, String

	Get-VisioShapeCell -Cells LocPinX,LocPinY -GetResults -ResultType Double

	ShapeID LocPinX LocPinY
	------- ------- -------
	      4  0.5625  0.5625
	      3  0.3125   0.625
	      2  0.6875     0.5

	

### the -Cell Parameter and Wildcards

Use * to get all the cells

	Get-VisioShapeCell -Cell *


Wildcards are supported

	Get-VisioShapeCell -Cell Fill*

Multiple wildcards are supported

	Get-VisioShapeCell -Cell Fill*,Lock*


### Setting Cell Values

To set the value of a ShapeSheet cell use Set-VisioShapeCell and pass in a dictionary


	Set-VisioShapeCell  @{ FillForegnd="rgb(255,0,0)" }

Using Set-VisioPageCell to set page properties. In the example below, the active page is resized.

	Set-VisioPageCell @{ PageWidth=3 ; PageHeight=4}

Set all Visio Pages to the Same Width

	Set-VisioPageCell @{ PageWidth=1 } -Pages (Get-VisioPage * )