# DME throttle position sensor (TPS) processing

The TPS switch processing routine is located at 1BC1 and is called from the main loop. 

The raw TPS reading comes from channel 6 of the ADC and is thus stored in 16h. This value is used as input to the simple map at 1124:


| TPS value (0x16) | Value |
|---|---|
| 0 | 3 |
| 137 | 2 |
| 184 | 1 |
| 231 | 0 |

| Switches closed | TPS signal (volts) | Map 1124 Value |
|---|---|---|
| both | 0-2.7 | 3 |
| idle only | 2.7-3.6 | 2 |
| WOT only | 3.6-4.5 | 1 |
| neither | 4.5-5 | 0 |


```
X1bc1:	
	mov	dptr,#X1124
	lcall	X05cd
	rrc	a
	mov	23h.1,c
	rrc	a
	mov	23h.0,c
	ljmp	X1047
```
