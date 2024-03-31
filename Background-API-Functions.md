There are four background layers available. Each of them are 32x32 titles in size where 30x20 of them are visible on screen at a time.

## Setup
### ERAPI_SetBackgroundMode(a)                        
### ERAPI_SetBackgroundModeRaw(a)                     

## Load
### ERAPI_LoadBackgroundSystem(a,b)                   
- a: Background Layer
- b: Background Index

### ERAPI_LoadBackgroundCustom(a,b)                   
- a: Background Layer
- b: Background struct

### ERAPI_SetBackgroundPalette(a,b,c)
- a: Palette array
- b: Palette memory offset
- c: Palette size

### ERAPI_PaletteBackgroundSet(a,b,c,d)
- a: Palette array pointer
- b: Palette memory offset
- c: u8 Color Index (0-15)
- d: Palette size

If you want to manually specify palette colors using 24b hex values you can convert them to the 15b values needed with the following Macro:

    #define RGB(a) ((a>>16)/8 | (((a&0xFF00)>>8)/8)<<5 | ((a&0xFF)/8) << 10)
    
    // Usage: puts red, green, and blue into array
    u16 colors[] = { RGB(0xFF0000) , RGB(0x00FF00) , RGB(0x0000FF) };

### ERAPI_GetBackgroundPalette(a,b,c)
- a: Palette array pointer
- b: Palette memory offset
- c: Palette size

### ERAPI_PaletteBackgroundGet(a,b,c,d)
- a: Palette array pointer
- b: Palette memory offset
- c: u8 Color Index (0-15)
- d: Palette size

## Visual
### ERAPI_SetBackgroundOffset(a,b,c)                  
- a: Background Layer
- b: X Offset
- b: Y Offset
### ERAPI_SetBackgroundAutoScroll(a,b,c)              
- a: Background Layer
- b: X Offset
- b: Y Offset
### ERAPI_SetBackgroundMirrorToggle(a,b)              
- a: Background Layer
- b: Bitmask{0x01: Horizontal . 0x02: Vertical}  
### ERAPI_LayerShow(a)                                
- a: Background Layer
### ERAPI_LayerHide(a)                                
- a: Background Layer