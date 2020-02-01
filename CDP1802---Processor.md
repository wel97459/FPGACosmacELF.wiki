## CDP1802 - Processor

[<img src="https://cdn.discordapp.com/attachments/664986544284631040/673006639867101190/pn_ewoGlnWoWZ.png" width="200" />](https://cdn.discordapp.com/attachments/664986544284631040/673006639867101190/pn_ewoGlnWoWZ.png)
[<img src="https://cdn.discordapp.com/attachments/664986544284631040/673006823271301130/AcroRd32_jkRlOME4vg.png" width="200" />](https://cdn.discordapp.com/attachments/664986544284631040/673006823271301130/AcroRd32_jkRlOME4vg.png)<br>

The processor is a 1:1 re-creation of the original 1802, so I see no reason to rewrite the original documentation. And what follows is any changes that were made.

### Additions:
* A Full-width 16-bit address bus. If your project requires the 8-bit address bus and uses a latch to create the upper 8-bits, use **io_Addr** port.
* Debugging strings for checking states in the simulator. 

### Removed:
* XTAL output. Clock signals in an FPGA need special handling, you can easily generate this signal.

