# KLR error code (aka blink code) calculation

In this article we'll look at the details of how the KLR checks for error conditions that trigger the so-called *blink codes*. 

This routine is called after the trigger/reset routine, on every cycle. 

The process consists of checking various values against certain thresholds, and then calling an error event counter routine if the value is outside the allowed limits. There are separate event counter variables for the various kinds of error, and if any of them reaches zero, then the appopriate error code is stored in 33h. Elsewhere in the program, if 33h contains an error code, it has the following effects:

* it makes the boost control logic enter a kind of limp mode, where the cycling valve PWM is held at zero
* above 1500rpm the diagnostic LED will stay on
* below 1500rpm the LED is made to blink the error code

The error codes are pretty transparent: if value __21h__ is stored in 33h, that corresponds to the __2-1__ code from the service manual, and will make the LED blink out a group of 2 followed by 1, and so on. 

It will help with understanding the routine if we first take a quick look at the error counter routine, since it's called very frequently throughout the blink code routine. 

This routine is called with the event counter in r0, r1=33h, the current blink code in r2, and c=1 means there was an error event:

```
0x32a mov  a,#$3C		;3C = 60
0x32c xch  a,@r0
0x32d jnc  $0331		;r0 gets reset to 60 if there's no error
0x32f dec  a
0x330 mov  @r0,a		;count is dec'd and stored back if c (error)
0x331 jnz  $0335		;just return if the error counter isn't 0 yet
0x333 mov  a,r2			;r2 should contain the BCD value for the error
0x334 mov  @r1,a		;now the address in r1 (33h) has the error BCD
0x335 ret
```
The value 3Ch (60) is the standard error count threshold - an error event has to happen this many times to trigger a blink code. But some error cases skip instruction 32A and call this routine at 32C, having set their own custom error counter. 

Either way, if c=0 then there isn't an error condition in this particular case, and if the counter isn't already zero, we just return. 

If c=1, that means we do have an error condition, so we decrememt __a__ which was loaded from r0 via the xch, and move it back into r0. If we have reached zero, then we simply transfer the code from r2 into 33h. Other parts of the program that care about the value in 33h will take it from there. 


```
0x200 mov  r1,#$33
0x202 mov  a,@r1
0x203 add  a,#$EE		;238
0x205 jnc  $0215		;jump if 33h <= 17
0x207 add  a,#$EC		;236
0x209 jc   $0215
0x20b mov  r0,#$73	    ;only get here if 33h is between 18 or 19, which it never is
0x20d mov  @r0,#$2D		;45
0x20f mov  r0,#$31		;31h = counter for knock system self-test
0x211 mov  @r0,#$2
0x213 jmp  $0243   		;up to this point seems to be left over debug/diagnostics code?
```

First, we have the knock sensor related codes:
```
0x215 mov  r0,#$44      ;rpm
0x217 mov  a,#$E4		;228
0x219 add  a,@r0
0x21a jc   $022F		;jump if rpm axis >= 28, i.e. rpm <=3520
0x21c mov  r0,#$2F      ;knock sensor noise level
0x21e mov  a,#$89		;137
0x220 add  a,@r0
0x221 mov  r2,#$22		;knock sensor installation issue
0x223 jc   $022A		;jmp if 2F >= 119 decimal
0x225 dec  r2			;high engine noise level from knock sensor (bearings, lifters etc.)
0x226 mov  a,#$FA		;250 decimal
0x228 add  a,@r0		;c=1 if 2F is <= 5
0x229 cpl  c			;c=0 (no error) if 2F <= 5
0x22a inc  r0
0x22b call $032A		;if 2F > 119, it's a knock sensor installation issue. If 2F < 5, it's a noise issue. ALSO THIS IS WHERE '89 DIVERGES (note: seems to be related to "also 3-3 but pressure sensor is ok" note in the Test Plan for 4-1 code)
0x22d jmp  $0243
```
We skip this section if rpm <= 3520, jumping to the MAP sensor check instead. The knock sensor noise channel is stored in 2F and it's inverted, with a 2.5v bias. Thus 128 represents the minimum possible noise level, and 0 is the highest. Here we use 119 as the lowest noise threshold; a value higher than that indicates it's too quiet. 

If the lower threshold is met, then we decrement the error code in r2 to 2-1, the code for the noise level being too high. The threshold for this is <=5 - any lower than that is too much noise to reliably detect knock. 

At the end, c=1 if there as an error condition, and we call the error event counter with r0=30h, which is the error counter for both of these issues. 

After this check, we unconditionally *skip* the MAP check, jumping to the battery checks at 243. So we either check the noise level form the knock sensor, *or* the MAP sensor, depending on that 3520rpm threshold - but never both. They share the same error counter, so if we cross this rpm threshold before the counter reaches zero, and the other variable isn't showing an error, then the counter will get reset. 

Next we have the MAP sensor check, 3-3:

```
0x22f mov  r0,#$43		; TPS position (map axis version)
0x231 mov  a,@r0
0x232 cpl  a
0x233 add  a,#$18		;24
0x235 jc   $0243		;c=1 if 43h<24, i.e. 53+24=77 degrees
0x237 mov  r0,#$52
0x239 mov  a,@r0		;load current MAP sensor pressure into a
0x23a add  a,#$BF		;add 191
0x23c cpl  c			;c=1 means an error, 0 means no error (checked in 0x32a/0x32c). So it's an error if the add did not carry, iow the MAP pressure value was <=64, that is ~54kpa or -7.8psi (that is 45kpa or 6.5psi before 10 was added in the ADC routine)
0x23d mov  r2,#$33		;this appears to be setting the code for a bad MAP sensor
0x23f mov  r0,#$30		;is this the event count for "bad MAP sensor"?
0x241 call $032A
```
We skip this if the throttle position is less than about 77 degrees. Otherwise we check 52h (MAP sensor reading) and count it as an error if the value is <= 64. Since the MAP sensor routine adds 10 after reading the raw value, this should correspond to approximately 1v. 

```
0x243 mov  r0,#$2E		;2E= batt +V
0x245 mov  a,@r0
0x246 add  a,#$72		;72h=114
0x248 jc   $024C		;jump if 2Eh > 141
0x24a mov  @r1,#$12		;blink code 1-2 batt voltage low
0x24c mov  a,@r0
0x24d add  a,#$6B		;107
0x24f jnc  $025A		;jump if 2Eh <= 148
0x251 mov  a,@r1
0x252 xrl  a,#$12
0x254 jnz  $025A		;jump if we don't have 1-2 in 33h
0x256 mov  @r1,a		;erase low batt blink code if voltage went up?
0x257 mov  r0,#$3A		;TPS processed position (in degrees)
0x259 mov  @r0,a		;overwrite TPS power supply with 0?
0x25a mov  r0,#$41		;41h = CV duty cycle
0x25c mov  a,@r0
0x25d clr  c
0x25e jnz  $0262
0x260 call $02B1 		;reset the boost error event counter 35h to the value 64h (100)
0x262 mov  r0,#$60		;load boost error location 60h into r0 (target - actual boost, so overboost is negative)
0x264 mov  a,@r0		;load actual boost error into a
0x265 mov  r2,#$32		;3-2 blink code value for "boost too high"
0x267 jb7  $027B		;boost error is 1's comp. so bit7=overboost
0x269 mov  r0,#$44		;44h contains rpm axis
0x26b mov  a,@r0		;load rpm axis value into a
0x26c add  a,#$DB		;add 219
0x26e jnc  $0272		;c=0 if rpm is > ~2800
0x270 call $02B1		;this resets 35h to the value 64h (100), so no event count for underboost at low rpm
0x272 mov  r0,#$60		;r0 now points to boost error location again
0x274 mov  a,@r0		;load boost error into a
0x275 dec  r2			; r2 now=31h, 3-1 blink code value for "boost too low"
0x276 cpl  a
0x277 add  a,#$20		;add 32 (i.e. subtract 32 because we just cpl'd)
0x279 jc   $027D		;c=1 means the boost error was < 32
0x27b add  a,#$20		;jmp to here if overboost (from 0x267), with a=boost error from 60h. We also get here if the previous -32 operation didn't carry, i.e. the underboost error was >=32.
0x27d cpl  c			;for underboost, c=1 if the error was < 64. For overboost, c=1 if the error was > 32  
0x27e mov  r0,#$6C		;set in ADC MAP read; used to rate limit updates to 52h (current measured boost), and rate limits error checking to 1/4 on rising boost
0x280 mov  a,@r0
0x281 jnz  $0289		;skip to the next test if boost error checking is being rate limited by 6Ch
0x283 mov  r0,#$35		;here, r0 is an input parameter to a generic event counter routine
0x285 mov  a,#$64
0x287 call $032C		;error counter routine. c=0 no error. c=1, we have an error
0x289 mov  r0,#$3C		;next test, 3C = raw throttle position ADC value
0x28b mov  a,#$F4		;244
0x28d add  a,@r0		;c=1 if 3C>11?
0x28e cpl  c			;c=1 if 3C<=11
0x28f mov  r2,#$41		;4-1 blink code for TPS power
0x291 jc   $0298		;jump if 3C <= 11 (that must mean bad TPS power?)
0x293 mov  a,#$24		;36
0x295 add  a,@r0		;c=1 if 3C>219
0x296 inc  r2			;4-2 code for TPS signal
0x297 mov  a,@r0
0x298 mov  @r0,a		;if we skipped to here, we're overwriting 3C
0x299 mov  r0,#$36		;36h = counter for TPS errors
0x29b call $032A		;error event counter (c=1=error, 0=no error)
0x29d sel  mb1
0x29e call $0500
0x2a0 sel  mb0
0x2a1 call $0336
```
