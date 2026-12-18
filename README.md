# Max Tang

I explore how electrical designs behave under real constraints, from voltage margins to backpressure. My projects pair design files with tests and traceable results.

[Website](https://soramax.xyz/) · [EE Intelligence](https://soramax.xyz/tools/ee-intelligence/)

<!-- hardware:start -->
## [Hardware Projects](https://soramax.xyz/hardware/)

### 12 V to 5 V Buck Converter

<a href="https://github.com/Max-Sora/buck-converter-pcb"><img src="images/buck.png" width="370" alt="Oblique KiCad rendering of the fan supply with J1, the feedback divider, U1, L1 and C4/C5 identified."></a>

The simulated rail passed the load step but fell to 4.84659 V at a low tolerance corner.  
[Repo](https://github.com/Max-Sora/buck-converter-pcb) · [Case study](https://soramax.xyz/hardware/buck/)

### RTL Storage Datapath & CRC-32

<a href="https://github.com/Max-Sora/rtl-storage-datapath"><img src="images/rtl.png" width="370" alt="Eight rising edges showing two stalled cycles and a CRC-valid pulse at 75 ns."></a>

A 30,000-cycle RTL regression accounted for every accepted word, including words flushed by reset.  
[Repo](https://github.com/Max-Sora/rtl-storage-datapath) · [Case study](https://soramax.xyz/hardware/rtl/)

### Automated Test & Report Pipeline

<a href="https://github.com/Max-Sora/hardware-test-automation"><img src="images/autotest.png" width="370" alt="Two CSV inputs pass through voltage screening and produce HTML, Excel and JSON reports."></a>

A constant 12 mV offset survived perfect correlation and triggered a review in a synthetic 5 V test.  
[Repo](https://github.com/Max-Sora/hardware-test-automation) · [Case study](https://soramax.xyz/hardware/autotest/)

- **DDR3L Byte-Lane Routing** · [Repo](https://github.com/Max-Sora/ddr3l-byte-lane-routing) · [Case study](https://soramax.xyz/hardware/ddr/)
- **SKY130A CMOS Current Mirror** · [Repo](https://github.com/Max-Sora/sky130-cmos-current-mirror) · [Case study](https://soramax.xyz/hardware/cmos/)
- **RF Matching & Stability** · [Repo](https://github.com/Max-Sora/rf-amplifier-matching) · [Case study](https://soramax.xyz/hardware/rf/)
- **Pump Scheduling Under Time-of-Use Pricing** · [Repo](https://github.com/Max-Sora/pump-scheduling-optimization) · [Case study](https://soramax.xyz/hardware/pump/)

<!-- hardware:end -->
