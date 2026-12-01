# DME region coding

The 944 Turbo DME comes with special maps and other options for a total of four different "regions". These are regions only in the sense that they share the same engine management requirements. In practice, only three of the four are reachable (see below). The regions listed in the Porsche documentation are:

* USA (excluding California)/Canada/Australia/RoW with optional catalytic coverter/O2 sensor
* RoW without catalytic converter/O2 sensor
* California/Japan
* Switzerland/Sweden

In the software, the region is encoded via two separate bits: 25h.6 and T0. These are set by two adapters as follows:

* the altitude switch on US cars can be replaced by a 1.8k resistor; this sets 25h.6, indicating RoW (i.e. no catalytic conveter/O2 sensor)
* there's a dedicated "code plug" in the DME harness which can be left open or shorted

The complete selection logic then looks like this (closed means short-circuit):

| Region | Altitude connector | Code plug | 25h.6 | T0 |
|-----------|-----------|-----------
| USA etc. | open (closed above 3000ft) | open | 0 | 0 |
| RoW | 1.8k | open | 1 | |0 |
| CA/Japan | open | closed | 0 | 1 |
| Switzerland/Sweden | 1.8k | closed | | 1 | | 1 | 

From this it's easy to see that the altitude switch is not compatible with the RoW setup, i.e. having no cat/O2, since the altitude switch needs to be closed to trigger the high altitude enrichment, but that would interfere with RoW map selection. 

As we'll see when we look at the code below, the CA/Japan region is not really selectable, and is actually always the same as the US region. 

First we'll look at the logic that actually determines the region. Then we'll take a look at what difference(s) the region setting actually makes. 

## Decoding the region

Inside the DME, the altitude connection goes to ADC channel 4, which has a 1k pull-up resistor. Therefore when the switch is open, channel 4 sees 5v and when the switch is closed, it sees 0v. When the switch is replaced with a 1.8k resistor, then ADC channel 4 sees ```5*(1.8k/1k+1.8k) = 3.2v``` (based on the standard resistor divider formula). 

The routine at 1BD8 uses the value read from channel 4 (stored in 14h) as the input to the following map:

Map 0x1296:

| 0x14 |    Value |
|------|----------------|
| 0 | 1 |
| 46 | 3 |
| 128 | 2 |
| 200 | 0 |

In volts, this gives:

| volts |    Value |
|------|----------------|
| 0 | 1 |
| 0.9 | 3 |
| 2.5 | 2 |
| 3.9 | 0 |

Clearly with the altitude switch present, we'll get either 1 or 0 from this map, and with the 1.8k resistor, we'll get 2. In order to get 3, we'd need a resistor of approximately somewhere below 1.4k. This doesn't seem to have been one of the documented options. In fact it would result in both 25h.6 and 25h.7 being set, which wouldn't make much sense: 25h.7 indicates that an altitude correction (-6.25% fuel) is needed, so having this set all the time doesn't seem useful. 

The routine itself is very simple and works similarly to the TPS processing:

```
X1bd8:	
	mov	dptr,#X1296
	lcall	X05cd
	rrc	a
	mov	25h.7,c
	rrc	a
	mov	25h.6,c
	nop	
;
	org	1be7h
;
	jnb	25h.6,X1bee
	clr	20h.7
	ajmp	X1bf0
;
X1bee:	
	setb	20h.7
```

This code simply shifts the value read from the map into carry twice: the first result is stored into 25h.7 and the second into 25h.6. Thus the first bit being set (map output = 1 or 3) indicates that the altitude switch has triggered, and the second bit being set (map output = 2) indicates a RoW setup. 

If 25h.6 is set, then 20h.7 is cleared, and vice-versa. This flag, 20h.7, gates the lambda control routine. 

## The effect of region coding

The main effects of region coding are:

1. map selection
2. lambda control

As noted earlier, if the car is coded as RoW, then lambda control is skipped completely. There's not much more to say about that aspect. 

Map selection is a little more complicated. For many fuel and timing maps, there are four choices, based on the code plug and the presence of the 1.8k resistor. 

The typical pattern we see throughout the code where region-dependent map look ups happen is like this:

```
mov	r2,#4fh
acall	X1ff2
lcall	X051d
```

Here, as usual r2 is loaded with the US-region map number (79 in this example, which is the main part throttle fuel map). Then the region dependent map selection routine at 1FF2 is called:

```
X1ff2:	
	clr	a
	mov	c,t0
	rlc	a
	mov	c,25h.6
	jnc	X1ffd
	rlc	a
	add	a,r2
	mov	r2,a
X1ffd:	
	ret
```

The effect of the first three instructions is to load __a__ with the value of T0. Next we check 25h.6 - if this is clear, we return without changing r2 at all. Thus the code plug only matters if the 1.8k resistor is also in place. This makes the CA/Japan region unreachable in practice: those regions use the same maps as the US version. 

If 25h.6 is set, then we end up rotating __a__ left again and adding 25h.6. So if we already had __a=1__ (from T0 being set) then we now have __a=3__, otherwise we just have __a=1__.

Thus we return with r2 either unchanged, or with 1 or 3 added. Sticking with our example from earlier, we would get the following result depending on the region coding:

| Hardware configuration | Region | Part throttle fuel map |
|------------------------|---------|-----------------------|
| No 1.8k or code plug | US | 79 |
| 1.8k, no code plug | RoW | 80 |
| 1.8k, with code plug | Switzerland/Sweden | 82 |

## Maps

87 - ISV max load map: 88, 90 are different, 87 is the same
4 - all 4 point to different maps
