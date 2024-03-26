Not all math operations are inherently supported on embedded hardware. These are software implementations to provide more math capability natively.

## Operator Functions
                           
### ERAPI_Div(a,b) - Division                                 
### ERAPI_Mod(a,b) - Modulos                         
### ERAPI_Sin(a,b) - Sine
- a: u8 Angle
- d: u16 Multiply
- Return: s16 Result

### ERAPI_Cos(a,b) - Cosine
- a: u8 Angle
- d: u16 Multiply
- Return: s16 Result

## Random Numbers

### ERAPI_RandInit(a)
- a: Seed value for random number generation
### ERAPI_Rand()         
- Return: Random value up to 32b max
### ERAPI_RandMax(a)
- a: Maximum value allowed
- Return: Random value up to maximum