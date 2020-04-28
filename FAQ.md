*Where can I get one?*
Until the project is in a relatively finished state you can't get one, but I do plan to sell some in the future.

*What about the GHETT-io/BARR-io?*
Originally stepIO was not intended to compete with GHETT-io or BARR-io, as it used a considerably slower microcontroller. However, with the new ARM-based redesign, the stepIO is able to utilize DMA and match the 1ms polling rates of these devices (and potentially exceed them when using serial mode). The stepIO is capable of light support, cabinet inputs, PIUIO emulation, and other features which make it stand out, but it comes at a higher cost. The GHETT-io and BARR-io still have value since they are far less complicated, as well as cheaper and easier to make.

*Is 1ms polling possible for legacy PIUIO mode?*
In official Pump games, the legacy PIUIO has a maximum polling rate of 8ms, due to using the outdated USB 1.1 protocol. This is true of all devices including the official PIUIO and thus not limited to stepIO, so Pump's polling is notably poor. On implementations without this limit, such as djpohly's kernel driver and IO2Key, it should be faster than the official PIUIO and should reach 1ms polling.