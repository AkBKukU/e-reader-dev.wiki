
## Setup
### ERAPI_SoftReset() 
### ERAPI_InitMemory(a)
Example: 

    ERAPI_InitMemory( (ERAPI_RAM_END - (u32)__end) >> 10);

### ERAPI_GetExitCount()
 
### ERAPI_ClearPalette()
Clears all color data in loaded palettes.

## Input
### ERAPI_GetKeyStateSticky()
### ERAPI_GetKeyStateRaw() 
- Return: bit masked value containing the following
  -  ERAPI_KEY_A      `0x0001`
  -  ERAPI_KEY_B      `0x0002`
  -  ERAPI_KEY_SELECT `0x0004`
  -  ERAPI_KEY_START  `0x0008`
  -  ERAPI_KEY_RIGHT  `0x0010`
  -  ERAPI_KEY_LEFT   `0x0020`
  -  ERAPI_KEY_UP     `0x0040`
  -  ERAPI_KEY_DOWN   `0x0080`
  -  ERAPI_KEY_R      `0x0100`
  -  ERAPI_KEY_L      `0x0200`

## Visual

### ERAPI_RenderFrame(a) 
- a: Number of frames to render before returning

Call this after you have finished positioning all sprites, backgrounds, and regions.

### ERAPI_FadeIn(a) 
- a: Frame count for animation

This must be called at the start of your game. The E-Reader fades out just before running your code and will stay dark if not done.

### ERAPI_FadeOut(a) 
- a: Frame count for animation


## Storage

### ERAPI_FlashWriteSectorSingle(a,b)	 
- a: Sector index
- b: Pointer to read data from
### ERAPI_FlashReadSectorSingle(a,b) 
- a: Sector index
- b: Pointer to read data into
### ERAPI_FlashWriteSectorMulti(a,b,c) 
// writes one or more sectors of "user" flash (bank1)
// parameters
- a: start sector (0 = first sector = offset 0x10000 in .sav file)
- b: points to memory containing data to be written to flash
- c: number of sectors to write, size of data pointed to by ptr should be at least (sectors * 0x1000) bytes

### ERAPI_ScanDotCode(a) 
- a: u8* Data (minimum 0x81C bytes)
- Return: u8 Status (0: ok, 1: read error, 4: timeout, 5: wrong region)