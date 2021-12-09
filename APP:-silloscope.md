Lives in the [wip/scope](https://github.com/patrickdowling/temps_utile-/tree/wip/scope) branch; may be subject to rebasing (should be up to date including the screen blanking).

Here’s the quick & dirty. Everything subject to change on a whim :)

[[images/scope.jpg]]

## Controls
- **UP** uni/bipolar for selected channel
- **DOWN** Change trigger type (rising, falling, ext1, ext2, none)
- **L encoder** Channel / change timebase (press to change edit mode)
- **R encoder** Voltage range / trigger level (press to change edit mode)
- **Long press L** Menu
- **Long press R** App menu as usual

## Display
Top `[?= trigger lost][trigger type]`

Bottom `[channel][timebase*][uni/bipolar indicator][vertical scaling*]`

Left `[>]` trigger level indicator, `[1]` `[2]` = 0 offset of channel

(*) Note that these values are for the whole screen, not per division.

## Known issues
- Sporadic freeze; I'm assuming it's "something" with reconfiguring the ADC/DMA on the fly.
- Input noise is highly dependent on hardware revision; Might make sense to lower ADC resolution from 12 to 8 bit since we only have 64px anyway :)
- Handling of lost triggers is questionable.
- Graticule divisions are somewhat meaningless (but the density is adjustable in the menu under `Graticule`).
- Linked modes might work. Sometimes they don’t.
- External triggering (TR1/TR2) is a hack and not super useful, but works (try using the same signal to TR and a CV input). It does glitch more often than regular rising/falling edge though.
- Frequency counter is pretty good at best, wildly wrong at times. May be removed.
- Shorter timebase; in theory there’s some headroom left, but probably not. The “500us” setting is running the ADC at 256Khz and the input conditioning isn’t set up for that anyway -- the change in signal level as timebase decreases is obvious.
- Longer timebases; probably possible.
- Naming in progress. I'm somewhat partial to _Temps UToole_.

## Tech
- The ADC code has been mostly rewritten; there are now two modes:
  * `ADC_MODE_NORMAL` is how things used to work
  * `ADC_MODE_BUFFERED` Supports faster update rates and reads input larger buffers (chunk size of 128) but for one or two channels only. Timing provided by PDB.
- `weegfx` has had some cosmetic work done.
- The ADC/TR changes mean there's some additional setup/teardown on app change. Hopefully nothing's broken...
- Since none of the TR inputs are connected to anything useful (timers etc) external triggers are "hacked" by setting up a DMA to read the current ADC buffer position.
- None of the TR inputs can be used for the hardware frequency counters so that's done in software. The current implementation counts the number of zero crossings per N buffers, but it might be better to derive the period from the sample counter.
- It's possible for some sample chunks to be "lost", the core 16KHz interrupt still drives the processing. It is fairly rare (see ADC debug screen).