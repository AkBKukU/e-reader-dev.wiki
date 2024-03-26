There are no native functions for arbitrarily drawing to the screen/framebuffer. But there is a concept called "regions", these give you a smaller section that you can fully draw too that are then added on top of the screen when rendered.

## Setup
### ERAPI_CreateRegion(a,b,c,d,e,f) 
- a: (unknown) 0,2=normal, 1,4,5,6,10=nothing, 3=messes with background tile memory
- b: (unknown) 0= no change, 4 = text grey if color is set, * text is black
- c: x position in tiles
- d: y position in tiles
- e: width in tiles
- f: height in tiles

### ERAPI_ClearRegion(a) 
- a: Region

### ERAPI_SetRegionColor(a,b) 
- a: Region
- b: Color code

## Drawing

### ERAPI_SetPixel(a,b,c) 
- a: Region
- b: x position in pixels
- c: y position in pixels
### ERAPI_GetPixel(a,b,c) 
### ERAPI_DrawLine(a,b,c,d,e) 
### ERAPI_DrawRect(a,b,c,d,e,f) 

## Text
### ERAPI_SetTextColor(a,b,c) 
### ERAPI_DrawText(a,b,c,d) 
- a: Region
- b: x position in pixels in region
- c: y position in pixels in region
- d: Text
### ERAPI_SetTextSize(a,b) 
### ERAPI_SetBackgroundModeRaw(a) 
### ERAPI_GetTextWidth(a,b) 
- a: Region
- b: Text
- Return: Pixel count
### ERAPI_GetTextWidthEx(a,b,c)
