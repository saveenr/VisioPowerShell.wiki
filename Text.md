### Setting Text

The Set-VisioShapeText command sets the text of shapes

        Set-VisioShapeText "Hello World"

NOTE: Previous to version 1.2.213, this cmdlet was called "Set-VisioText".

### Setting formatting 

$font = $doc.Fonts["Segoe UI"]
$fontid  = $font.ID
$props = @{ "CharFont"=$fontid ; "CharSize" = "14pt"}
Set-VisioShapeCell $props
