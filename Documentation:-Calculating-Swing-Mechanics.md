There are 3 types of mechanics that influence white swings / autoattacks. Normally, a white swing occurs x seconds after the previous one. In the case of dual wielders, each hand has it's own timer until the next swing. However, there are a few things that can get in the way of that.

1) Swing Reset  
2) Swing Clipping  
3) Swing Delay (OLD)  
4) Swing Delay  

As you read the examples, make sure to remember the distinction between casting something, and it landing. Autoattacks aren't always guaranteed to hit, and these calculations should be done on swing attempts, not swing connects.

###Swing Reset###

A swing reset is actually very simple. What happens is that, at any point during the swing, the timer will get reset to 0 and start over. In modeling terms, a swing reset (and nothing else) is always valued at losing half a swing. This is because the swing reset causes at best, no loss, and at worst an entire swing. On average this ends up being half of a swing lost.

Whenever this is tied to swing downtime, the downtime would be factored into the calculation first, then the swing reset. An example mechanic would be Vanish. Vanish has a downtime due to the time it takes for the stealth bar to activate and the player to cast Ambush, this can be half a second of downtime for example. This is then reduced further by that half swing loss.

Example:  
swing_rate = how many swings you cast per second  
d = downtime  
a swing reset  
n = some chunk of time this is in respect to (ie, a cooldown)

`swing_rate *= d / n`  
`swing_rate -= .5 / n`

###Swing Clipping###

Swing clipping is when, due to some mechanic preventing the autoattack, the swing is lost and starts anew. There's no delay, no nothing. The entire swing is lost. It's actually fairly easy to model, it's 1 swing lost multiplied by the probability and the frequency of this event occurring.

Example:  
swing_rate = how many swings you cast per second  
t = swing timer  
w = clip window  
n = some chunk of time this is in respect to (ie, a cooldown)

`swing_rate -= (w/t)/n`

###Swing Delay (OLD)###

Swing delays used to be simpler. Previously, autoattacks would attempt "as soon as you entered range", and the calculation for the average number of lost swings due to the delay was simple as well.

Worst case scenario you delay up to the entire duration of swing delay, and at best you would delay up to the entire duration minus 1 swing. The average swing loss would be the average of the 2 (the lower value should be brought to 0 if below that, ie, max(x,0)).

Example:  
swing_rate = how many swings you cast per second  
t = swing timer  
d = swing delay  
n = some chunk of time this is in respect to (ie, a cooldown)

`swing_rate -= (d/s+max(d/s-1, 0))/2`

###Swing Delay###

Swings delays don't work like that anymore, unfortunately. They're a lot more complicated to model. You see, every time your swing is being delayed due to whatever mechanic (out of range, usually), the swing timer is reset to 0.5, not the actual swing timer like you would have during a clipped swing. This happens every half second until the unit is in autoattack range on the next check.

This is not a clean equation. The following example is designed for swing delays in (1, 1.5) seconds. Larger delays require more terms, smaller delays require less. Each term needs to be updated if the swing delay is not in (1, 1.5) seconds. This equation can be simplified further, but it gets incredibly ugly to look at. Given what it looks like now, that's saying something.

Example:  
swing delay of 1.3 in this scenario  
swing_rate = how many swings you cast per second  
t = swing timer  
n = some chunk of time this is in respect to (ie, a cooldown)

`delay_remainder = 1.3 % .5`  
`num_sum = min(swing_timer, 1.3)`

`t0 = max(min( delay_remainder/swing_timer*1.5, 1.5 ),                  0)`  
`t1 = max(min( num_sum - delay_remainder,        .5 )/swing_timer,      0)`  
`t2 = max(min( num_sum - delay_remainder - .5,   .5 )/swing_timer * .5, 0)`

`swing_rate -= (t0+t1+t2)/swing_timer`

You can read more here: http://ravenholdt.net/index.php/forums/viewtopic.php?f=6&t=178