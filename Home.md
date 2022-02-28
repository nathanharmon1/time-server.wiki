Welcome to the time-server wiki!

This wiki contains guides on how to restore the time server system in the future should a component fail in some way.

*More pages to be added as the project progresses.*

## Documentation According to Fred Brooks

### Purpose

Maintain accurate time for use by the [James S. Markiewicz Solar Energy Research Facility](https://www.valpo.edu/college-of-engineering/facilities/solar-research-facility/). Accurate time is necessary to direct the facility's heliostat (like a solar panel, but with mirrors instead) so that the sun points to the research facility.

### Environment

#### Time Sources/Nodes

The time nodes are designed to be run on Raspberry Pis. Specifically a Raspberry Pi 4 Model B. More hardware info can be found on [the hardware page](https://github.com/nathanharmon1/time-server/wiki/Hardware-Used).

#### Time Host

The time server and the monitor to view time are designed to run on the same machine. We designed this to work on a Raspberry Pi 4 Model B 2GB, though any Linux environment should work provided software dependencies on OpenNTPD, Python, and Go can be met. Any compiled portions may need to be recompiled for architectures other than armv7.

### Domain and range

Should the time system which we are designing catastrophically fail for any reason, no threat is posed to drivers on Sturdy Rd due to inflatable screens being used ([as seen in this picture](https://marvel-b1-cdn.bc0a.com/f00000000181213/www.valpo.edu/college-of-engineering/wp-content/uploads/sites/56/nggallery/solar-research-facility/Solar-17.jpg)). Nonetheless, providing time to the heliostat's computer consistently is a requirement, as the available time during the summer for research to occur is limited. Time should be provided according to the Network Time Protocol (NTP).

### Functions realized and algorithms used

### Input-output formats

### Operating instructions

### Options

### Running time

The program should execute as fast as possible to mitigate any delay in time due to long computation time. During performance testing, any bottlenecks we identified will be mathematically adjusted using a constant.

### Accuracy and checking

#### Accuracy

Prior to this setup, a time deviation occurred greater than 5 minutes using the motherboard's RTC. The client's requirements require accuracy within 30 seconds of actual time. In practice, we would like to have accurate time to be within 0.5-1.5 seconds.

#### Precision

Time sources are averaged to reduce variation due to inaccuracy in any individual sources. If any source differs from the group greater than 10 seconds, a warning should be logged.

#### Validation

Solar time conversion is validated using unit testing. Time sources are validated against other sources. The aggregated time can then be validated by comparing it with an external personal device such as a phone. As explained earlier, a variation in any node that is greater than 10 seconds will provide a warning to be resolved.