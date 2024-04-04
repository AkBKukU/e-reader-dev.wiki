These functions make it possible to draw number values and times onto a background layer directly instead of using a [region](https://github.com/AkBKukU/e-reader-dev/wiki/Region-API-Functions).

## Number Printing
You can print a number up to 65,535 (unsigned 16 bit) directly to a background.

### ERAPI_BackgroundDrawNumber(a) 
 - a: ERAPI_BACKGROUND_DRAW_NUMBER* Args

First loads/copies system sprite tiles and then draws number.

### ERAPI_BackgroundDrawNumberNewValue(a,b) 
 - a: ERAPI_BACKGROUND_DRAW_NUMBER* Args
 - b: u16 New Value

First updates number value and then draws number.

### ERAPI_BackgroundDrawNumberIncValue(a,b) 
 - a: ERAPI_BACKGROUND_DRAW_NUMBER* Args
 - b: u16 Increase Value 

First updates number value and then draws number.

### ERAPI_BackgroundDrawNumberGetValue(a) 
 - a: ERAPI_BACKGROUND_DRAW_NUMBER* Args
 -Return: u16 Number

Get current number value. Does not draw number.

### ERAPI_BackgroundDrawNumberBlink(a,b) 
 - a: ERAPI_BACKGROUND_DRAW_NUMBER* Args
 - b: u16 Speed (higher is slower)

Changes blink speed.

### Struct Data Info

        struct _ERAPI_BACKGROUND_DRAW_NUMBER {
                u8 bg; // background layer (0-3)
                u8 pal; // palette index
                u8 x; // x in tiles
                u8 y; // y in tiles
                u16 system_sprite_number; // system sprite to use (4107, 4112, 4120, 4121, 4135, 4137, 4141, 4142, 4149, 4151, 4157, 4189, 4191, 4196, 4200, 4201, 4202 or 4203)
                u8 amount_digits; // amount of digits to draw
                u8 amount_extra_zeroes; // amount of extra zero digits to draw on the right (so basically draws number times 10, 100, 1000, ...)
                u8 fill; // 0: use spaces, 1: use zeroes
                u8 loaded_sprite; // stores the loaded/copied sprite tiles index (0-7)
                u16 value;
        };

## Time Printing
You can print a times as frame counts that are split by minutes & seconds directly to a background.

### ERAPI_BackgroundDrawTime(a) 
 - a: ERAPI_BACKGROUND_DRAW_TIME* Args

First loads/copies system sprite tiles and then draws time.

### ERAPI_BackgroundDrawTimeNewValue(a,b) 
 - a: ERAPI_BACKGROUND_DRAW_TIME* Args
 - b: u16 New Value

First updates time value and then draws time.

### ERAPI_BackgroundDrawTimeIncValue(a,b) 
 - a: ERAPI_BACKGROUND_DRAW_TIME* Args
 - b: u16 Increase Value

First updates time value and then draws time.

### ERAPI_BackgroundDrawTimeBlink(a,b) 
 - a: ERAPI_BACKGROUND_DRAW_TIME* Args
 - b: u16 Speed (higher is slower)

Changes blink speed.

### Struct Data Info

        struct _ERAPI_BACKGROUND_DRAW_TIME {
                u8 bg; // background layer (0-3)
                u8 pal; // palette index
                u8 x; // x in tiles
                u8 y; // y in tiles
                u16 system_sprite_number; // system sprite to use (4107, 4112, 4120, 4121, 4135, 4137, 4141, 4142, 4149, 4151, 4157, 4189, 4191, 4196, 4200, 4201, 4202 or 4203)
                u8 separator; // 10="." 11=":" 12="/" 13="-"
                u8 format; // 0="mm:ss:ff" 1="mm:ss" 2="mmss" 3="mm" 4="mm:ss" 5="mm" 6="mm" 7="" (mm: minutes, ss: seconds: ff: hundreds of a second)
                u16 value; // value in frames (60 frames = 1 second)
                u8 loaded_sprite; // stores the loaded/copied sprite tiles index (0-7)
        };
