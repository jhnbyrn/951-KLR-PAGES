# DME cold/warm start flags

The 944 came out at a time when emissions standards in the US were getting stricter but were still much looser than today (late 2026). One thing in particular that was different back then was that cars were only required to meet emissions standards at fairly warm temperatures. I believe tests were done at or above 20C.

The DME software has a specific emissions control strategy that targets the test conditions. This strategy is activated if the engine temperature is above a threshold of roughly 15C when the car is started. A pair of flags are set within the code that serve as a record of whether or not the engine was above this temperature during cranking, and if it was, then certain changes are made to the [fuel](dme_fuel_enrichments_overview.md) and [timing](dme_ignition_timing_calculation_overview.md) warmup adjustments. The flags are 25h.4 and 25h.5 (more details below). 

To be clear, these changes are still applied at a range of temperatures that go far above this 15C threshold. They don't depend on whether the engine temperature is above that threshold or not - they only depend on whether it was above that threshold when it was started. So we can reasonably infer that these changes were intended to target a certain ambient temperature, and that target temperature seems to conincide closely with the temperature where cars were required to meet emissions standards, with a few degrees of headroom (around 5c). 

This special warm-start strategy consists of three changes:

* the warm-up fuel enrichment is reduced (roughly halved) starting at around 16C
* part-throttle ignition timing is retarded by about 10 degrees at 16C
* closed loop lambda control is activated at 21C (instead of the 55C target used for cold starts, i.e. below 15C)

The graphs below illustrate these details - note that the timing graph here compares Maps 18 (US warm start) and 19 (RoW), but Map 20 (US cold start) is identical to 19, so I just re-used the image I already had from the timing article linked above. Map 18 is the special one for warm starts:

![](images/dme_fuel_calculation/engine_temp_maps_43_45_overlay_1.png)

![](images/ignition_timing/pt_temp_correction_overlay_maps_18_and_19_1.png)

Presumably the fuel change was done to allow the lambda control loop to function - it has a limited range of correction and might not be able to keep the AFR at 14.7 if the full warmup enrichment was being applied. 

The timing adjustment is presumably intended to force the catalytic converter to heat up faster. Late ignition timing produces hotter exhaust gas. It's worth noting that the idle timing always has a similar warmup adjustment for US cars, even for cold starts. So the effect of the warm start strategy is to extend this to part throttle operation. 

Since these changes are not applied when the cold start flags are set (i.e. temperature was below 15C during cranking), and also not applied to RoW cars, it seems reasonable enough to infer that Porsche didn't think they were optimal for driving, but did it because it was necessary to pass emissions tests. 

That's the big picture - the remainder of this article will concentrate of the implementation details. 

## Setting the cold start flags

The relevant routine is called just after the [region coding](dme_region_coding.md) routine. It handles both setting and clearing of the *cranking flag* 23h.2, and setting the cold start flags when appropriate. The cranking flag is used many times throughout the code for fuel, timing etc. 

The code is shown below along with a pseudo-code translation afterwards. But here's a quick explanation of what it does: the first block checks if rpm is above 160. If so, then it might be time to clear the cranking flag - this is done based on the temperature-dependent threshold from Map 3. 

If the rpm is not above 160, (or it is, but it's not quite time to clear the cranking flag), then we proceed to the block that sets cranking flag and the cold start flags. 

After setting the cranking flag, we check if 20h.7 is set. This flag is the master switch for lambda control; if it's not set then we're not doing lamnda control. The usual reason for this would be that the DME is region coded as RoW (see the region coding article linked above for more info on this). In the event that 20h.7 isn't set, both cold start flags are cleared, and thus have no effect. 

Next, once we know that 20h.7 is set, we look up two separate temperature thresholds and set each of our two cold start flags if the temperature is lower than the respective threshold. In fact both thresholds are set to the same value, which comes out to around 14.7C. Of course [it's hard to be very precise with these temperature values](ntc_info.md) so I usually refer to this threshold as "about 15C". 

```
X1bf0:	
	mov	a,#10h
	movc	a,@a+dptr
	clr	c
	subb	a,37h
	jnc	X1c03
	mov	r2,#3
	lcall	X051d
	clr	c
	subb	a,37h
	jc	X1c21
	ret
;
X1c03:	
	setb	23h.2
	jnb	20h.7,X1c1c
	mov	a,#6fh
	movc	a,@a+dptr
	cjne	a,rb2r3,X1c0e
X1c0e:	
	cpl	c
	mov	25h.5,c
X1c11:	
	mov	a,#6dh
	movc	a,@a+dptr
	cjne	a,rb2r3,X1c17
X1c17:	
	cpl	c
X1c18:	
	mov	25h.4,c
	ajmp	X1c20
;
X1c1c:	
	clr	25h.4
	clr	25h.5
X1c20:	
	ret	
;
X1c21:	
	clr	23h.2
	ret
```

1160+10h = 1170 which contains 4, i.e. 160rpm.

Thus this code means

```
if rpm > 160:
	a = map_lookup(map 3)
	if rpm > a:
		clear 23h.2
		return
else:
	set 23h.2
	if 20h.7:
		a = dptr(1160+6F=11CF) # contains 55h, i.e. 85, or ~14.7C
		if ntc_ii < a:
			set 25h.5 # note that c is complemented so the logic is backwards
		a = dptr(1160+6D=11CD) # contains 55h, so still 14.7C
		if ntc_ii < a
			set 25h.4
		return
	else:
		clear 25h.4
		clear 25h.5
		return
```

* Map 3 (rpm threshold for clearning the cranking flag 23h.2):

| Engine Temperature (0x13) | Value (rpm/40) | rpm |
|---|---|---|
| -34.61 | 18 | 720 |
| 2.24 | 20 | 800 |
| 45.66 | 20 | 800 |

So 720 and 800 are the thresholds for turning the cranking flag OFF, depending on temperature. This really has no bearing on the cold/warm start stuff, but since it's in the same place I'm including it for completeness. 


## Using the cold start flags

Flag 25h.4 is used during ignition timing calcualtion, and for the lambda control temperature threshold, and 25h.5 is used during fuel enrichment (although as we saw above, their respective temperature thresholds are set to the same value). 
The pattern used when these flags are tested is that if they are set, then the routine at 1D10 is called, which simply adds 2 to the map value in r2. So this serves as a way of selecting an alternate map:

```
X1d10:	
	mov	a,#2
	add	a,r2
	mov	r2,a
	ret
```

There aren't that many places where this is used so we can easily examine them in detail here. 

### Warmup enrichment

There's only one instance in the fuel enrichments routine where the flag is used, and it's when Map 43 is loaded into r2:

```
X1da9:	
	jb	25h.5,X1db0    ;test the cold-start flag
	acall	X1ff2      ;call the usual region-based map selection routine
	ajmp	X1db3
;
X1db0:	
	lcall	X1d10      ;add 2 to r2
X1db3:	
	lcall	X051d      ;call the map lookup routine
```

So based on the logic above, Map 45 will be substituted for 43 if the car was started below 14.7C. Now Maps 43 and 45 are [warmup-enrichment](dme_fuel_enrichments_overview.md) maps, and they add fuel all the way up to somewhere around 70C. As can be seen from the graphs earlier, they do differ starting around 16C, all the way up that max temperature. 

So the warmup fuel enrichment is still being affected at 70C depending on the temperature at which the car was originally started. 


### Warmup timing adjustment

The cold start timing flag 25h.4 is first used in the block at 1C32 to select Map 6 as an alternate for Map 4. These are temperature based adjustments for timing, but they are identical anyway. Both maps have a dip in timing that pulls about 5 degrees around 16C. It's worth noting that the RoW equivalent, Map 5, doesn't have this dip - it's obviously intended to help warm up the catalytic converter. 

Next the cold start flag is checked at 1C50 to select Map 20 as an alternative to Map 18. These are part-throttle temperature adjustments. For the cold-start case (Map 20), there's no adjustment (all values are literal 20, which means zero degrees). But if the cold start flag is *not* set, then Map 18 is used which has a huge dip in timing at 16C - around 10 degrees. 

### Lambda threshold

At 1CEA, the lambda routine chooses between 21C and 55C as the threshold to activate closed loop fuel control, depending on the state of 25h.4. 

```
X1cea:	
	jnb	25h.4,X1cf1
	mov	a,#6eh
	sjmp	X1cf8
;
X1cf1:	
	mov	a,#49h
	jb	23h.0,X1cf8
	mov	a,#48h
X1cf8:	
	movc	a,@a+dptr
	mov	r2,a
	jb	24h.5,X1d01
	mov	a,#4ah
	movc	a,@a+dptr
	add	a,r2
```

Since the dptr base value is 1160, this code will use the value from 1160h+6Eh=11CE for the temperature threshold if 25h.4 is set, and the value from 1160h+48h=11A8 otherwise. 

These values correspond to roughly 50C and 16C respectively. 

In the 1CF8 block, the value from 1160h+4Ah=11AAh (7h), which corresponds to around 5C is added if closed loop hasn't activated yet - this is the hysteresis calculation, so the actual thresholds are about 55C and 21C respectively. 

So in summary if the flag is set, then closed loop control is activated only above 55C. If the flag is clear, then closed loop control is activated around 21C. In both cases closed loop remians active once entered, unless the temperature drops by at least 5C (which is not impossible on very cold days, but fairly unlikely). 

Thus a warm start will cause closed loop control to be activated very quickly (about 6 degrees warmer than the cranking temperature). 

And that pretty much covers it for how the cold start flags are used!




