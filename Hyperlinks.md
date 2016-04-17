
## add a hyperlink on a shape

   New-VisioHyperlink -Address "http://www.microsoft.com"

## get the hyperlinks set on shape

    Get-VisioHyperlink

        Address     : "http://www.microsoft.com"
        Default     : FALSE
        Description :
        ExtraInfo   :
        Frame       :
        Invisible   : FALSE
        NewWindow   : FALSE
        SortKey     : ""
        SubAddress  :
        ShapeID     : 1

        Address     : "http://www.google.com"
        Default     : FALSE
        Description :
        ExtraInfo   : ""
        Frame       :
        Invisible   : FALSE
        NewWindow   : FALSE
        SortKey     : ""
        SubAddress  :
        ShapeID     : 1

## Remove Hyperlinks

    # Removes the first hyperlink
    Remove-VisioHyperlink -Index 0

    # Removes the third hyperlink
    Remove-VisioHyperlink -Index 2
