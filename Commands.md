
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