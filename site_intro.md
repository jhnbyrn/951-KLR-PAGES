# A deep dive into the Porsche 944 engine management system

In this article, we'll explore the concept of engine management systems and the problem they solve. This is aimed at readers with at least some understanding of software, and I'll also assume that you know:

* the basic idea of how a piston engine works (the four cycles etc.)
* a basics of embedded software (i.e. what a microcontroller is, and the kinds of situation where they're used)
* some very basic ideas of signal processing (i.e. digital vs analog signals, analog-to-digital conversion etc.)

You don't need to know these things in great detail - just a high level, conceptual understanding should be enough, though you might feel prompted to read up on some of these things in a little more detail. 

## Engine management - first principles

It's best to start with energy. The energy to power a petrol engine comes from the petrol. But in order to extract that energy, we have to mix the fuel with air in a certain ratio, and burn it. It takes a lot of air, and the ratio of air to fuel (commonly called *AFR*) needs to be within a fairly precise range (say, from 10:1 at the "rich" end, to maybe 16:1 at the "lean" end, with 14.7:1 being the usual target). 

Given where the energy comes from, you might expect that we could control the power output of an engine by controlling how much fuel we give it, since that's where the energy comes from. In fact that's exactly how diesel engines are controlled. But for reasons we won't get into here, that won't work with petrol, so petrol engines are actually controlled primarily by limiting (i.e. *throttling*) the amount of air entering the engine. The rate of air flow is then measured, and based on that measurement (and a few other variables), an appropriate amount of fuel is mixed with the air before burning. 

When you push or release the accelerator pedal, you're just controlling the rate of air flow entering the engine. Somehow the rate of air flow must be measured and the fuel metered out appropriately based on that measurement. In the old days, that *somehow* was a carburettor. They eventually became very sohpisiticated and complicated, but being purely mechanical devices they have limits on how sophisiticated they can be. One problem is that the fuel requirements don't depend solely on airflow. Its really much more complciated than that: engine block temperature and driving conditions play major roles, and the amount of fuel needs to be increased for starting, for cold conditions and many other cases. This fuel increase above the usual ratio 14.7 is known as *enrichment*. And the need for various enrichments at different times greatly complicates mechanical fuel delivery systems. But later those systems were replaced with electronic ones that give us far greater control, which is the subject of this discussion. 

Next I'll say just a little about sparks. The mixture of fuel and air has to be ignited in order for it to burn. That's achieved by a spark plug; as far as I know this fact hasn't changed since the earliest petrol engines. 

But control of the spark plug - i.e. the timing of the spark - that has changed a lot! 

If you you have ever cycled a bicycle, you'll know that it doesn't pay to push equally hard at all points in the pedal's rotation. For instance, you don't push with all your strength when the pedal is at the top of its travel, i.e. 12 o clock. Or when it's at 6 o clock (the bottom). That's clearly a waste of effort. You might think the 3 o clock position is optimal. But note that you push for a certain minimum length of time, and you don't want to be still pushing when the pedal is at the bottom. So you probably want the 3 o clock position to be near the *middle* of the push, and that means you want to start somewhere around the 1 or 2 position. You might not have thought about in that kind of detail before, but you're probably doing something like that intuitively. 

It's similar for piston engines. When the air/fuel mixture burns it expands and creates a force that grows to a peak and then dies away, and we want that force to peak at a point in the crankshaft's rotation that makes the best use of it. It turns out that this is actually around 14 degrees past the 12 o clock position (the 12 o clock position is commonly called top-dead-centre or TDC).

The air/fuel mixture burns at a rate thats dictated by chemistry, and doesn't really depend on the engine's speed. So if we want the force to peak at a certain angle after TDC, then we need to fire the spark a certain fixed amount of time before that. If we measure the *angle before TDC* at which we fire the spark, clearly this needs to be a bigger angle at higher engine speeds, in order for the peak force to coincide with the our desired 14 degree angle after TDC. 

So, measured as an angle, our spark timing must depend on engine speed. But wait, it's even more complicated than that! It turns out that we actually don't *always* want peak force at this mechanically optimal angle. For complicated reasons, we need to be able to vary the angle at which peak force occurs, and this means that spark timing needs to be influened by other variables besides engine speed, such as airflow, temperature and many other things. Can you imagine trying to come up with a purely mechanical arrangement that can handle this? In those old mechanical systems, the ability to adjust timing based on these variables was very limited. As with fuel, computerized management of spark timing gives us total control based on any variable we want - if we can measure it, we can use it to influence the output. 

## Engine management systems generally

We're concerned with petrol/gasoline powered piston engines in this discussion. The main task of an engine management system is to make sure that the engine gets the right amount of fuel, and the right spark timing. A third, less critical goal is maintaining a stable and accurate idle speed. 

Up until the late 70s all this was generally done mechanically on virtually all cars. Fuel was metered by a carburettor, and spark timing was controlled by a mechanical distributor. 

Around that time electronic fuel injection systems started to appear. At first, they were electronic but not really computerized, and only handled metering the fuel. Ignition was still handled mechanically, and often there were still some relatively crude fuel adjustments for cold start enrichment etc. 

For a system to be called a true electronic engine management system, I'm going to decree that it must handle fuel and spark timing, and further it must handle the fuel situation *completely*. That is, all enrichments for cranking, cold starting, warmup etc.

The Bosch Motronic system used in the Porsche 944 was certainly an early example of a true engine management system - maybe the first. 

Modern engine management systems are really complicated, with operating systems, networks, over-the-air updates etc. But let's consider the simplest system that can be called a true engine management system. Such a system needs these inputs at an absolute minimum:

* the crankshaft angle (relative to TDC)
* the rate of mass airflow entering the engine

As outputs, it must produce (again, at an absolute minimum):

* a fuel injection signal
* a spark signal

In practice though, even the simplest systems use more inputs and outputs than these. Here's a better (but still not really complete) list:

__inputs__
* crankshaft angle
* engine speed (this can be calculated using the angle measured at different times)
* mass airflow
* engine temperature
* approximate throttle position (idle, part throttle, wide-open throttle)

__outputs__
* fuel injection
* spark signal
* idle control signal

So the software for any engine management system must process these critical inputs and produce the three outputs listed above. Everything else is relatively minor optimizations and improvements. 

In very broad strokes, this processing is done in softare by making extensive use of lookup tables or maps. These maps will typically have either one or two axes, and provide an output value that can be readily converted into the appropriate signal. Inputs into these maps are typically engine speed, airflow, and temperature, but often the map inputs are other values that are calcualted from these basic inputs. Most outputs are not simply generated from one such map lookup, but by a series of map lookups. The outputs of each map are combined, scaled etc. and turned into quantities that can be used to control the output signals.

Let's consider these input and output signals briefly. The inputs are naturally analog quantities; the sensors that measure theraw inputs generally produce varying analog voltages, which are converted to digital values in order to be read and procssed by the computer (more on that shortly). 

The outputs are fundamentally analog quantities too; we need to be able to vary the fuel quantity, spark timing etc. in very fine increments. So naturally you might expect that digital output quantities calculated by the system should be converted into varying analog voltages. But actually generating varying analog voltages as outputs is troublesome and not really needed in most cases. Instead, the outputs usually take advantage of a very simple form of digital-to-analog conersion called *pulse width modultion*, or PWM for short. You can think of this as a kind of hybrid signal in the sense that it's natively easy to produce from a digital source, and yet at the same time it can control a physical device with analog precision. The idea is that the output is switched on and off (digitally) at some fixed freuqncy, i.e. it's *pulsed*. But the *duration* of these pulses is variable from some very small percentage of the total period, to the entire period (or very close to it). 

Let's consider these outputs one by one:

* fuel injectors - these are simply on or off. When they're on, they allow pressuried fuel to spray into the engine intake. The longer the on-pulse is, the more fuel we get. The fuel pressure is held at a constant value above the air pressure in the intake, so that the rate of spraying is always predictable - it depends only on the duration of the fuel pulse (which we commonly call the pulse *width*). 
* spark timing - this signal controls the ignition coil, which is a kind of transformer that powers the spark plugs, and it's mostly just a question of timing. The coil needs to be charged for a short time (this period is known as *dwell*) and then it's simply turned off to fire the spark. So there's no real analog conversion needed here - the timing thats done within the software is the "analog" quantity
* idle control - the engine is kept at a stable idle speed by means of a valve that controls how much air is allowed in when the accelerator pedal is all the way up. This idle valve allows air to bypass the closed throttle valve, so that the engine can remain running. The amount of bypass air is controlled by a valve, and the position of the valve is controlled by a PWM signal. 

So the software creates output signals mostly by calculating appropriate pulse widths, and/or by timing the digital switching of things precisely. 

With this in mind, it should make sense that the inputs are mostly fed into an analog-to-digital converter (ADC) before getting to the software, but the outputs are generally *not* sent to a digitial-to-analog converter (DAC), because the devices that are contolled by these output signals are designed to be controllable by on/off voltages, and the precision just comes from fine timing, which the software can do on its own. 

## Bosch Motronic ML1.x

Now we're finally in a position to get into the specifics of the system at hand, the Bosch Motronic system. This system is based on the legendary Intel 8051 microcontroller. The 8051 is paired with an ADC0809 ADC which has 8 input channels and converts various analog sensor inputs into 8-bit values. This system was used in many cars including various Porsches and BMW E30s. The basic hardware and the program are almost identical, but they do vary a bit from model to model. When it comes to specific details, we'll focus on the version used in the late 8-valve variants of the Porsche 944 - that is, the 944 Turbo and the 85-89 non-Turbo (known as the *naturally aspirated* or NA version). 

In early versions, the program logic was in masked ROM in the 8051, and the maps were generally stored on a removeable 24-pin 4K EPROM. Starting in 1988, the DME configured the 8051 to read the program itself from the EPROM, and the EPROM was replaced with a 28-pin 8K version which contained the program and maps, all in one image. The 8051 presumably still contained the original code in its masked ROM - but with the EA pin tied low, it's not accessed. 

These devices  - the 8051, the EPROM and the 0809 ADC - form the heart and brain of the DME. The rest is mostly input signal conditioning, and output buffering/power amplification etc. Most of it has little to no bearing on the logic that we're concerned with, but there are a few things worth noting now so that they don't cause confustion later:

* this system uses a custom Bosch IC instead of the ADC to convert the crank sensor signals from analog waves into digital pulses. These signals are generated by VR sensors and are tricky to process via a standard ADC. 
* the O2 sensor (which I didn't explain yet) produces an analog voltage signal, but also doesn't use the ADC (more on this later!)
* there are several input signals that are inherently discrete and yet *do* the ADC:
  * the throttle position sensor (TPS)
  * the altimeter/region code plug
  * the fuel quality switch (FQS)

It's worth expanding on this last point a little. Each of these input devices produces a small number of discrete values. We'll take the TPS as an example. 

The TPS just uses two switches - one to indicate if the throttle is at the idle position, and one to indicate if it's wide open. Each switch can only be either on or off, so you might well expect that the state of these switches should be read by the GPIO pins of the 8051 instead of using an ADC channel. But the fact is that despite the 8051 having 40 pins total, there really is a shortage of I/O pins! On the other hand, the 0809 ADC has 8 channels and while it uses up a lot of 8051 pins, it's absoutely necessary to have anyway because we really need it for things like the airflow and temperature signals. So any spare channels on the ADC can be used for discrete inputs as a way of saving microcontroller pins. 

The way these discrete inputs work is as follows:
1. the input is fed to a simple resistor divider network to create discrete voltage levels
2. the voltage output of the resistor network goes to an ADC channel
3. the software uses the raw converted voltage value from the ADC as the input to a map, whose output is the matching discrete value of the original input. 

So the chain of processing for these signals is __discrete -> analog -> discrete__. Since the TPS has two on/off switches, there are 4 possible values, and the TPS map in the software contains 4 entries. The FQS has 8 positions, so it requires an 8 entry map. Region coding uses 2. So in total, this technique saves seven 8051 input pins at a cost of three ADC channels, but since the ADC chip comes with 8 channels, these channels don't really cost anything extra. 


## Turbocharging and knock control - first principles

Earlier I mentioned that in order to get the energy from fuel, the fuel has to be mixed with air. I commented that "it takes a lot of air." but I didn't go into much detail. Now let's examine that comment in a bit more. It takes around 14-15 parts air to one part fuel. The ideal ratio does vary but this is a good starting point for our discussion.  But this ratio is by *mass*, not by volume. Fuel is much heavier than air! A pound of fuel (that is, a few cups) weights about as much as a refrigerator's volume of air. And we need almost *15 times* that weight of air to burn our few cups of fuel - so basically a small room full of air to burn a few cups of fuel. But look at the engine - it's tiny! Somehow we have to get all that air into that tiny engine, burn it, and get the burned exhaust out again, all in a very short time. Therefore getting an engine to make more power isn't simply a case of giving it more fuel. You do have to give it more fuel, of course - that's where the energy comes from. But that's the easy part. The hard part is getting the extra air you need in (and then out again) quickly enough. And I really do mean *the* hard part; this is the central problem of performance engines - it's all about air flow! 

So for a given engine, if we want it to make more power, we actually have very few choices available:

* we can make the cylinders bigger, so that the pistons displace more air with each cycle; this is the simplest way
* we can leave it the same size but make it spin faster - that way we still displace more air in a given time
* we can leave it the same size and the same speed, but get more air through it in a given time by compressing the air

The first option is the way to go if you can get away with it. But it's inefficient because it increases mechanical losses. 

The second option has its advantages. The engine can be small (and thus light), and when you don't need the power, it can be pretty efficient. But engines that make their power at very high speeds can be hard to live with. And this approach also has other mechanical downsides that we won't get into in detail here. In brief, the forces acting on the internal parts increase with the square of the engine's speed, so it gets difficult to make an engine that doesn't explode at very high rpm. 

The third option is the most complicated conceptually, and might look like a last resort - but is actually surprisingly practical. It can result in an engine that behaves like a small, efficient engine when we don't need the power, and a lot like a big one when we do. And it doesn't have to spin any faster than a small engine to make the increased power so we avoid all the problems of small high-revving engines. 

Briefly, there is a fourth option, that allows us to cheat a bit. The trick is that we don't really need *air* to burn the fuel - what we need is *oxygen*. Air just happens to be the most convenient source of oxygen, most of the time. But as we have seen, it's bulky. If you can supply oxygen in a more compact form then you can burn a lot more fuel without doing any of the three things listed above. This is the basic idea behind nitrous oxide injection, which is the least practical (but the most dramatic and most Hollywood-friendly) way to make more power. 

Let's come back to that third option. Compressing the intake air is called *forced induction* or *supercharging* and there are two ways to do it:

* a belt driven pump (commonly just called a *supercharger*)
* an exhaust driven pump (called a turbo-supercharger, but usually just called a turbocharger or turbo for short) 

They both force more air into the engine than would otherwise fit, by compressing it. The difference is where the energy to do that compression comes from. Superchargers take the required energy from the engine's output; turbos take it from the heat of the exhaust. Superchargers are thus a little parsitic. For example, a supercharger that adds 50 horsepower might take 15 horsepower to work, so the net gain is really 35. But a turbo that adds 50 horsepower has no corresponding on drain the engine - the energy that drives it would have been wasted as exhasut heat anyway! But let's clarify one thing: the extra power isn't *free* in either case. In *all* cases you pay for the extra power in the form of the extra fuel that you must burn - it's just that with a belt driven supercharger, you pay for a bit more than you actually get. 

Superchargers are used on some high performance cars but turbos have emerged as the most popular way to squeeze the maximum performance from a given engine size. Nowadays, turbos are used largely to meet emissions standards; cars that previously might have had, say a 3L engine now have a 2L with a turbo, and they can match or exceed the power of the previous generation, but still meet stricter fuel economy and emissions standards.

But back in the late 70s and early 80s when turbocharging was still something of a novelty, it was exclusively used for high performance cars - and it presented a number of new problems for engine management. In the case of the 944 Turbo, we'll get to see exactly how these problems were solved. And this is really cool because these were big problems that really challenged manfuacturers - and you'll get to see how some of the smartest engineers in the business solved them. 

What are these problems? In brief, *boost control* and *knock*. 

Boost is the term used to refer to the extra pressure (over and above atmospheric pressure) that the intake air of a turbocharged engine has. A turbo works by compressing intake air via a fan. The fan is driven by a shaft which in turn is spun by the hot expanding exhaust gas passing through a turbine (i.e. another fan). So a turbo is really a positive feedback loop. It makes the engine make more power, and that results in more exhaust energy, and the increased exhaust energy makes the turbo spin faster, compressing the intake air even more, and causing the engine to make even more power...you can see where this is going. Like all positive feedback systems, there needs to be some way to regulate the contribution it makes or else things will get out of hand. 

Knock is a problem that any engine can suffer from, but it's greately exasperated by the increased pressure and heat of turbo engines. It's an uncontrolled burning process; after the spark ignites the air/fuel mixture, instead of burning steadily and predictably, it will sometimes start to burn in multiple places at once and get out of control. This can destory an engine if left unchecked. 

You might ask, why do turbo engines create more heat than non turbo engines? Well firstly it's important to remember that *most* of the energy that you get when you burn the fuel in an engine turns into heat. Only a relatively small amount turns into kinetic energy. So an engine that makes more power must always make more heat. But turbos make even more heat still, because compressing air heats the air, and also because the hot exhaust gas can't flow away from the engine as freely as with a non-turbo car. We need that exhaust gas to drive the turbine, so the exhaust must be under significant pressure, which tends to keep the engine hot. 

The solutions to these two problems, boost control and knock, are intertwined. Early turbocharged engines had very primitive boost control, and as a result they had to be tuned very conservatively to prevent the engine from being destroyed by knocking. The advent of electronic boost and knock control changed all that and allowed cars like the 944 Turbo to be pushed close to the limit of what was physically possible. To achieve this, a separate ECU was developed to work alongside the Motronic DME. This ECU is known as the KLR. This is a pretty rare setup - a few other cars did it in the 80s, but eventually it became common to have boost and knock control integrated into a single ECU along with the main engine management task. The 1987 16-valve 944S and it's later variants had a single ECU with integrated knock control (though not boost control). But the 944 Turbo kept this dual-ECU solution for the entire model lifespan, which ended in 1990. 

## The Porsche 944 KLR

In pretty much all boost control systems, the means of regulation is an exhaust valve called a *wastegate*. The wastegate can open to allow exhaust gas to bypass the turbo, or close and force all the gas through the turbo, or do something in between. The force that actuates the wastegate comes, conveniently, from the boost pressure. In the early, simple systems, some very basic mechanical arrangement regulated the air pressure to the wastegate actuator. This suffered from the same fundamental limitation as mechanical fuel and spark timing systems. But computereized electronic boost control allows the use of software with arbitrary logic to regulate this air pressure signal via a solenoid valve. The KLR monitors the actual boost via a pressure sensor, and compares this to a map of target boost, then regulates the air pressure to the wategate to make the actual boost track the target curve as closely as possible. 

At the same time, the KLR also monitors the engine for knock using a piezo sensor attached to the engine block. If it detects knock, it adjusts the ignition timing, delaying the firing of the spark by a few degrees, which is the standard way to mitigate knock. This results in a reduction of power but saves the engine from damage. The KLR has the ability to montior each cylinder individually for knock, and adjust the spark timing separately for each one so that the engine can be kept running on the ragged edge of what's possible, in total safety. All this stuff is considered very basic, standard tech for any car now, but in the mid 1980s it was revolutionary. 

As with the DME, the KLR is based on an Intel microcontroller and an ADC. But instead of the common 8051, the KLR uses a more primitve device - the MCS-48 (specifically the 8039 variant). Presumably this was cheaper. It does run at a higher speed (11Mhz vs 6Mhz for the DME's 8051) and that could have been a factor too. But it's simplistic instruction set and minimal timer and interrupt resources definitely complicated the code. Like the late model DMEs, the entire program (including maps) lives on an EPROM - in this case, a 24-pin 4K chip. 
