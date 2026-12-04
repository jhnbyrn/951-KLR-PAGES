# DME region coding overview

All 944 models came equipped with fuel maps and other software features that were specific to certain *regions*. These are roughly speaking geographic regions, but with a few exceptions. 

You can read the details of how this is implemented, with code examples and map details [here](dme_region_coding.md). 

Here we'll just cover the big picture. You can also read about this in the service manual and the [DME/KLR Test Plan](reference/DME_KLR_Test_Plan.pdf) but we'll go a little deeper here than those resources do. 

There are two connectors for region coding on the 944 DME harness, and the DME is coded to a particular region based on the combination of plugs installed in these connectors. The two plugs are called the *code plug* and the *impedance adapter* in Porsche documentation. The code plug is just a short circuit connector, and the impedance adatper is a 1.8 kohm resistor. The code plug has a dedicated connector in the harness; the impedance adapter goes in place of the altitude switch. 

## What are the regions?

The most important distinction is usually between places that required a catalytic converter, and places that didn't. This distinction corresponded closely (but not exactly) to:

* the US (catalytic converter required)
* everywhere else (generally not required). 

So it's fairly common practice to divide 944s (and probably other contemporary cars) into *US* and *Rest-of-Word (RoW)* versions. 

In fact there the real situation was a bit more nuanced than that - the catalytic converter was optional in RoW cars, and was apparently required in a few other countries besides the US. According to Porsche documentation, the actual 944 "regions" were as follows for the 1980s 8v cars (notes in parenthesis added by me):

* USA *(excluding California)*/Canada/Australia/RoW with optional catalytic coverter/O2 sensor
* California/Japan *(catalytic converter required but with slightly different lambda tuning)*
* RoW without catalytic converter/O2 sensor
* Switzerland/Sweden *(catalytic converter not required, but stricter emissions limits applied)*

Even with these subtleties, it's pretty safe to refer to cat-equipped cars as "US cars" etc, since RoW cars that came with a cat should be configured more or less identically. 

Here's how the various regions are coded using the code plug and impedance adapter:

| Region | Altitude connector | Code plug connector |
|-----------|-----------|-----------
| USA etc. | altitude switch, or nothing | nothing |
| RoW | impedance adapter | nothing |
| CA/Japan | altitude switch, or nothing | code plug installed |
| Switzerland/Sweden | impedance adpater | code plug installed |

## Which region should I code my car to?

The really short answer to this is: whichever region it was originally sold in. However, these cars are old and have been around the block so to speak, so it's definitely possible that the car no longer matches the original region's configuration. 

Let's get one thing out of the way: if you are looking for ways to upgrade the car, you should know that there are no performance gains waiting to be unlocked by region coding. __The fuel and timing maps for wide-open-throttle are identical for all regions.__

Ideally you should set the region coding to match the car's *actual* configuration. 

There's a complete list of which maps are region-dependent in the code walkthough article (linked at the top of this article). 

### Cars with catalytic converters

Probably the single most important thing to say is that if your car has a catalytic converter, then it *must* have an O2 sensor, and it must run in the appropriate mode, i.e. like a US car, with closed loop fuel control. Not only will the catalytic converter not work properly without this, it may get damaged. 

This configuration is achieved simply by omitting the impedance adapter. Cars that came this way generally had an altitude switch in place of the impedance adapter, so if your car has that switch and it's plugged in, you should be good to go. If that switch isn't present or isn't plugged in and you want to keep it like that for some reason, then just make sure there is nothing else plugged into that connector on the harness. The altitude switch is either open (sea level) or closed (above 3000ft). Both the open and closed conditions of the alititude switch are seen as the same by the DME for region coding purposes. 

To meet California/Japan standards, the code plug should be installed. This will result in the same fuel and timing maps being used as the general US configuration, but the lambda control is slightly different. 

### Cars without catalytic converters
If the car doesn't have a cat, then it doesn't make much sensse for it to have an O2 sensor. Nevertheless such cars do exist in the wild. It's hard to belive they came that way originally, but since they're out there now we might as well discuss this situation. You can safely run the car in either US or RoW modes in this case. To run in RoW mode, unplug the altitude switch and install a 1.8k resistor in its place. I don't know if the original impedance adapters are avaialble, but all you need is the resistor in a suitable connector housing. 

If you run an O2 sensor equipped car in RoW mode, the sensor will be ignored and the car will run in open loop mode all the time. There's no need to uplug or remove the sensor in this case.

Cars that have no cat and no O2 sensor should simply run in RoW mode, i.e. with the impedance adapter. The part throttle fuel map for closed loop mode (i.e. cat/O2 equipped cars) is richer. Normally the AFR is pulled back in the lean direction to the ideal AFR by the closed loop control. Therefore a car with no O2 sensor (or a disconnected sensor) will run rich at part throttle if the impedance adapter is not installed. 

The RoW part throttle fuel map is already set to the correct AFR without the need for closed loop correction.

Additionally, the RoW acceleration enrichment map retains some enrichment even when the car is fully warmed up; the US/cat-equipped cars have this enrichment phased out completely by around 60C. 



