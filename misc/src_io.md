# Namespace `PoC.io`


The namespace `PoC.io` offers different general purpose I/O (GPIO) implementations,
as well as low-speed bus protocol controllers.

## Sub-Namespace(s)

 - [PoC.io.ddrio](src_io_ddrio) - Double-Data-Rate (DDR) input/output abstraction layer. 
 - [PoC.io.iic](src_io_iic) - I²C bus controllers
 - [PoC.io.jtag](src_io_jtag) - JTAG implementations
 - [PoC.io.lcd](src_io_lcd) - LC-Display bus controllers
 - [PoC.io.mdio](src_io_mdio) - Management Data I/O (MDIO) controllers for Ethernet PHYs
 - [PoC.io.ow](src_io_ow) - OneWire / iButton bus controllers
 - [PoC.io.ps2](src_io_ps2) - Periphery bus of the Personal System/2 (PS/2)
 - [PoC.io.uart](src_io_uart) - Universal Asynchronous Receiver Transmitter (UART) controllers
 - [PoC.io.vga](src_io_vga) - VGA, DVI, HDMI controllers

## Package(s)

The package `io` holds all enum, function and component declarations for this namespace.

**List of Files:**
 - io.pkg.vhdl


## Entities

 -  `io_Debounce`
 -  `io_7SegmentMux_BCD`
 -  `io_7SegmentMux_HEX`
 -  `io_FanControl`
 -  `io_FrequencyCounter`
 -  `io_GlitchFilter`
 -  `io_PulseWidthModulation`
 -  `io_TimingCounter`
