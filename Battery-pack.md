# Battery
* Voltage: 3.6V
* Chemistry: NiMH
* Cells: 3
* Size: AA

# NTC (Thermistor) white cable
* 22°C - 10kOhm
* 35°C - 6kOhm
* 5°C  - 30kOhm 
* MF58 10kOhm ? 3950K/4500K?

# Plug
* JST PH 2mm 3pin

# ADC Voltage Map
| Box ID | User | voltage in V | ADC raw | charging | notes |
| -- | -- | -- | -- | -- | -- |
| B-Dev Blue | SciLor | 4.160 | 2824 | 0 |  |
| B-Dev Blue | SciLor | 4.250 | 2882 | 0 | Max |
| B-Dev Blue | SciLor | 4.390 | 3188 | 1 |  |
| B-Dev Blue | SciLor | 4.440 | 3195 | 1 | Max |
| Lila | SciLor | 3.686 | 2489 | 0 |  |
| Lila | SciLor | 3.659 | 2478 | 0 | Shut Off Message |

Voltage measurement TP38
```
from machine import Pin
from machine import ADC
p_charger = Pin('GP17', mode=Pin.IN)
p_charger.value()
adc = ADC()
p_battery = adc.channel(pin='GP5')
p_battery.value()
```