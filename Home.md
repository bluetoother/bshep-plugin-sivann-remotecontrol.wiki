|  Service Name  |  Service ID  |  Char. Name           |  Char. ID  | Char. Value                                                       |  
|----------------|--------------|-----------------------|------------|-------------------------------------------------------------------|  
|  **Key**       |   0xBB70     |  Multistate Selector  |  0xCC32    | id(uint8), flags(uint8), mStateIn(uint8)                          |  
|  **DIN**       |   0xBB00     |  Digital Input        |  0xCC00    | id(uint8), flags(uint8), dInState(boolean)                        |  
|  **AIN**       |   0xBB10     |  Analogue Input       |  0xCC02    | id(uint8), flags(uint8), aInCurrValue(float), sensorType(string)  |  
|                |              |  AIN Conf.            |  0xBB11    | config(boolean)                                                   |  
|                |              |  AIN Peri.            |  0xBB12    | period(uint8)                                                     |  