Sprites are supported at a hardware level on the GBA. The E-Reader adds even more functionality for managing them on top of that making them easier to use.

## Management
### ERAPI_SpriteCreateSystem(a,b)                     
### ERAPI_SpriteCreateCustom(a,b)     
- a: Palette index
- b: ERAPI_SPRITE
### ERAPI_SpriteFree(a)
- a: Sprite Handle
### ERAPI_SpriteToggleVisible(a)
- a: Sprite Handle
### ERAPI_SpriteShow(a)       
- a: Sprite Handle
### ERAPI_SpriteHide(a)       
- a: Sprite Handle

### ERAPI_SetSpritePalette(a,b,c)
### ERAPI_GetSpritePalette(a,b,c)
### ERAPI_SpriteSetPaletteIndex(a,b)
- a: u16 Sprite Handle
- b: u8 Palette Index (0-15)

## Movement
### ERAPI_SetSpritePos(a,b,c)       
- a: Sprite Handle
- b: X Position
- c:  Y Position                  
### ERAPI_GetSpritePos(a,b,c)              
- a: Sprite Handle
- b: pointer X Position
- c: pointer Y Position           
### ERAPI_SpriteMove(a,b,c)                           
### ERAPI_SpriteAutoRotateUntilAngle(a,b,c)           
### ERAPI_SpriteAutoRotateByAngle(a,b,c)              
### ERAPI_SpriteAutoRotateByTime(a,b,c)               
### ERAPI_SetSpriteAutoMoveHorizontal(a,b)            
### ERAPI_SetSpriteAutoMoveVertical(a,b)              
### ERAPI_SpriteSetPosAnimatedDuration(a,b,c,d)       
- a: u16 Sprite Handle
- b: u16 X Position
- c: u16 Y Position
- d: u8 Duration (fixed duration, variable speed, depends on distance)

### ERAPI_SpriteSetPosAnimatedSpeed(a,b,c,d)          
- a: u16 Sprite Handle
- b: u16 X Position
- c: u16 Y Position
- d: u16 Speed (fixed speed, variable duration, depends on distance)

## Animation
### ERAPI_SpriteFrameNext(a)                          
- a: Sprite Handle
### ERAPI_SpriteFramePrev(a)                          
- a: Sprite Handle
### ERAPI_SetSpriteFrame(a,b)                         
- a: Sprite Handle
- b: Sprite Frame Index
### ERAPI_SetSpriteAutoMove(a,b,c)                    
### ERAPI_SpriteAutoAnimate(a,b,c)                    
- a: Sprite Handle
- b: Animation speed in frames
- c: 0 = Start Animating Forever
-    1 = Stop Animation
-    2 > Number of frames to animate for -2 (ex. 12 animates for 10 frames)
### ERAPI_SpriteAutoScaleUntilSize(a,b,c)             
### ERAPI_SpriteAutoScaleBySize(a,b,c)     	          
### ERAPI_HANDLE_SpriteAutoScaleWidthUntilSize(a,b,c) 
### ERAPI_SpriteAutoScaleHeightBySize(a,b,c)	  
### ERAPI_SpriteSetFrameBank(a,b)                     
- a: u16 Sprite Handle
- b: u8 Bank Index
// Pokèmon system sprites have 3 banks, 0 = facing left, 1 = facing front, 2 = facing right.
// typedef struct _ERAPI_SPRITE ERAPI_SPRITE;

## Drawing
### ERAPI_SpriteDrawOnBackground(a,b,c)   	          
- a: Sprite Handle
- b: Background Layer
- c: Sprite Palette pointer
### ERAPI_SpriteMirrorToggle(a,b)          	          
- a: Sprite Handle
- b: Bitmask{0x01: Horizontal . 0x02: Vertical}  

## Interaction

### ERAPI_CalcDistanceBetweenSprites(a,b)             
- a: u16 Sprite Handle
- b: u16 Sprite Handle
- Return: u16 Distance

### ERAPI_CalcAngleBetweenSprites(a,b)                
- a: u16 Sprite Handle
- b: u16 Sprite Handle
- Return: u8 Angle (0-255)

## Collision

### ERAPI_SpriteSetType(a,b)                          
- a: u16 Sprite Handle
- b: u8 Type

### ERAPI_SpriteGetType(a)                            
- a: u16 Sprite Handle
- Return: u8 Type

### ERAPI_SpriteFindClosestSprite(a,b,c)              
- a: u16 Sprite Handle
- b: u8 Type
- c: u16* Distance (0 if no sprites of specified type exist)
- Return: u16 Sprite Handle (187 if no sprites of specified type exist)

### ERAPI_SpriteSetHitboxSize(a,b,c)                  
- a: u16 Sprite Handle
- b: u8 Width
- c: u8 Height

### ERAPI_SpriteCheckCollision(a,b)                   
- a: u16 Sprite Handle
- b: u16 Sprite Handle
- Return: u8 Collision (0: no, 1: yes)

### ERAPI_SpriteFindCollisions(a,b,c)                 
- a: u16 Sprite Handle
- b: u8 Type
- c: u32* Sprite Handles (not u16*)
- Return: u8 Number of sprites
