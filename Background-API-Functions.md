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

## Palettes
The background palettes are stored in a 256 byte block of memory. You can think of it as 4 layers with 64 colors each and as being indexed as 16x16 color positions. Palettes can be loaded as part of the initial struct passed to `ERAPI_LoadBackgroundCustom` and later by using the dedicated functions in this section. 

For both getting and setting the palettes two variations are provided, they both access the same API call, but one defaults to the first column of the 16 rows and the other has an option to specify which column to access in that row. Each of them can provide different benefits, for example, you can use `ERAPI_SetBackgroundPalette` to set a whole layer palette like this:

    const u16 palette_data[] = { 0x0000, 0xFFFF, 0x0FF0 };
    ERAPI_SetBackgroundPalette(&palette_data, background_layer * 4, sizeof(palette_data));

But you could also change one specific color using `ERAPI_PaletteBackgroundSet`:

    const u16 palette_data = 0x0FF0;
    ERAPI_PaletteBackgroundSet(&palette_data, background_layer * 4, 2, sizeof(palette_data));

If you want to manually specify palette colors using 24b hex values you can convert them to the 15b values needed with the following Macro:

    #define RGB(a) ((a>>16)/8 | (((a&0xFF00)>>8)/8)<<5 | ((a&0xFF)/8) << 10)
    
    // Usage: puts red, green, and blue into array
    u16 colors[] = { RGB(0xFF0000) , RGB(0x00FF00) , RGB(0x0000FF) };

### ERAPI_SetBackgroundPalette(a,b,c)
- a: Palette array
- b: u8 Palette Row Index (0-15)
- c: Palette size

### ERAPI_PaletteBackgroundSet(a,b,c,d)
- a: Palette array pointer
- b: u8 Palette Row Index (0-15)
- c: u8 Palette Column Index (0-15)
- d: Palette size

### ERAPI_GetBackgroundPalette(a,b,c)
- a: Palette array pointer
- b: u8 Palette Row Index (0-15)
- c: Palette size

### ERAPI_PaletteBackgroundGet(a,b,c,d)
- a: Palette array pointer
- b: u8 Palette Row Index (0-15)
- c: u8 Palette Column (0-15)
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