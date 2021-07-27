Q. **Can I use a Pi 2 / 3B / 4 / whatever with PiStorm**  
A. The PiStorm is only compatible with the Pi 3 series, specifically the Pi 3A+. It is not (yet) compatible with the Pi 4 and a Pi 3B will need physical modifications or a taller stacking header block to fit to the board.

Q. **Can I use PiStorm in my Amiga 1200 / 2000 / 600?**  
A1. The current standard DIP64 PiStorm can be used in an A2000 either in the same was an A500 by replacing the 68K CPU chip or with a CPU Slot riser. A dedicated CPU slot version is still WIP.

A2. There is a WIP board for the A600 which is unreleased right now due to the current firmware being incompatible with the A600. once a compatible firmware is released, the A600 board will be available

A3. Amiga 1200 support will come in the form of a 32-bit PiStorm once the 16-bit version is some kind of stable. at this time it is an idea with no actual work having started on it yet.

Q. **How do I enable and use RTG?**  
A. Please see the instructions [here](https://github.com/captain-amygdala/pistorm/tree/main/platforms/amiga/rtg)

Q. **Where can I order a PiStorm?**  
A. Use the pinned form in the #signup channel of discord and you can either start a group buy or join another person's group buy to get a PiStorm for a really good price (dependent on ability to order the CPLD from JLCPCB. At this time the silicon shortage is playing havoc with the ultra cheap group-buys.)

Q. **Where can I find the current files to make my own PiStorm**  
A. Look in the Release Files section of the discord server and currently #pistorm-rev-b channel has a zip containing gerber files, BOM and placement files for submitting to JLCPCB

Q. **How much does a PiStorm cost?**  
A. There is no simple answer Current Chip shortages mean you cannot get them 100% assembled by JLC The SMD fully assembled price should not be much more than around $20USD (local delivery and taxes not withstanding) for the A500 version. but each group buy operator may have their own costs to deal with so please understand variations in pricing. However the CPLD needs to be purchased and fitted seperately now and this introduces much variability into the cost. True group buy 100% assembled cost is around $15 but the hand built nature of the final board means $40 is a more typical price

Q. **How do I order for JLC PCB? I've never ordered PCB's or PCB Assembly before...**  
A. follow this [guide](https://docs.google.com/document/d/1ORX4mLhMJySeeOtXmMbgd80VhJ2JcimCRQQjqB2-QJE/edit?usp=sharing)

Q. **I cant find any of the CPLDs, Where are there  EPM570T100C5 that don't have a stupid long lead time**  
A. The 570 seems to be EOL but the EPM240T100 (I5N or C5N) is a suitable substitute and the build files specify them in the BOM (by LCSC part number but the reference is still the old part name) - however both are hard to source now, and JLC has neither generally right now

Q. **What is available now?**  
A. A PiStorm adapter board for a Pi3A+ to fit in the DIP64 of an A500(+), A1000, A2000 (or in the CPU slot on a riser card) and CDTV. Versions that are Work In Progress are A600, and A2000 CPU slot. 
A1200/3000/4000 versions are future projects at this time. Pi 4 support is coming soon and CM4 adapter boards are also being looked at.

Q. **Can I just buy one from a shop? What's with this whole groupbuy thing?**  
A. PiStorm is an open source project. If you want, you can take the fabrication (gerber) files and get blank PCBs made up from any PCB manufacturer. JLC, PCBWay, DirtyPCBs, OSHpark etc. And order the components from the BOM and solder them up yourself. Claude has also made the production files to have them assembled at JLC PCB so that all the tricky SMD part soldering is taken care of. Compared to typical manufacturing places, getting small (in industrial terms) batches made is incredibly cheap. But still needs quantities of 10 or more to really take advantage as there are some fixed cost overheads per batch. As nobody has as yet taken up the mantle to get a large run made, there are a few stores to buy from, Amiga-Kit, Amigastore.eu and a few ebay sellers have done limited runs of them. but the CPLD shortage is making it hard for everybody right now

Q. **How long is the wait for a group buy PiStorm?**  
A. At this point it's unknown as the major component in the PiStorm build (the CPLD) has gone out of stock due to the semiconductor shortage. if you are not already expecting one to arrive, it may be a considerable wait until the parts are available again. This problem is affecting the entire electronics industry, from GPUs to cars.

Q. **How do I enable and use the PiSCSI interface?**  
A. Please see the instructions [here](https://github.com/captain-amygdala/pistorm/tree/main/platforms/amiga/piscsi)

Q. **Sysbench is showing < 20x the speed of an A600, I think it should be faster, what gives?**  
A. Check your power supply. If the 5V rail drops too low the Pi intentionally underclocks itself significantly to stay stable. Setting 'force-turbo' entry in /boot/config.txt may improve things, and there may be evil fire breathing dragons doing this.

Q. **I am an ultra n00b with linux and raspberry pi's. And I fear the terminal. Is there an easy to install one-click setup or guide?**  
A. At the moment PiStorm is very early stage development and is far from a finished product, that is in a constant state of flux. If you want to start using it now you should be comfortable with setting up Raspberry pi's, using the command line terminal, connecting via SSH, using git clone and generally be OK with stuff not working as you might expect. If you are not OK with this then maybe wait til the project is a bit more mature. 
Having said that, if you interested in helping out to achieve making it totally noob friendly then feel free to pitch in! (like contributions to this wiki)

Q. **There are different versions of the EPM240 and EPM570 CPLDs available, which ones can I use?**  
A. You can use EPM240T100 or EPM570T100 in either the C5, I5 or A5 variants. Whilst others are available (for example C4, C3, etc) you may have issues going forward as the firmware develops, so while they may work now, they may not in the future. The recommendation is to use one of those mentioned above and you are good to go.  
It has also been confirmed that the GT variant (eg. EPM570GT100C5N, or EPM240GT100C5N) also work. PLEASE NOTE that the GT version requires 1.8v VCC_INT, so to use these on PiStorm you have to populate U9 with an LM1117-1.8 and remove R5.

Q. **How can I shutdown the Pi before the Amiga to avoid corruption of the SD card?**  
A. The risk of corruption of the SD card is extremely low. In the hundreds of times the developers of PiStorm have power cycled Amigas we have not observed a corruption due to this. It is recommended (as with all Amigas in general) that you wait until any disk access is completed before powering down the Amiga. It is also highly recommended that you take backups of anything valuable on your SD card such as HDF images. This is also because SD cards are not SSDs, they do not have the relocation, self-repair and wear-levelling features of SSDs and are much more susceptible to hardware failure. All that being said are CLI and GUI tools made for the Amiga which is in a small HDF mounted by default in the current main branch which contains a few useful utilities. The Pistorm interaction tool (simply "Pistorm" in the Pistorm HDF image) will allow you to perform a number of tasks including a "safe shutdown" of the pi before you power off. Essentially analagous to having to "park" hard drive heads before powering them off BITD.

Q. **The 74LVC16373 is out of stock is there any alternative that can be used?**  
A. The 74LVC16373 is interchangeable with the 74LVC16374 (and A variants of both e.g. 16373A) so you are free to use either. Ideally they need to be the TSSOP package, but the SSOP version has been used, but is an extremely tight fit on the pads.

Q. **Can I use a Pi Zero with a PiStorm?**  
A. Not currently but in the WIP PROTO4 firmware there is experimental compatibility now with any Pi with a 40 pin header to work. Including a zero. Though it only makes it slightly faster than a stock A500+/A600. ![speeeeeeed demon](https://cdn.discordapp.com/attachments/800296283378155560/839194474638868540/PXL_20210504_173811624.jpg)

Q. **Is there a spare GPIO pin to initiate a shutdown?**  
A. No the whole GPIO band is in use getting 68k data to and from the amiga. And see above about shutting the pi down.

Q. **Are you sure? Really really really sure?**  
A. Yes

Q. **What about the camera port? I read that there's unused GPIO there?**  
A. No. There are plans to use the CSI2 port to pass native RGB data from Denise to have a single HDMI that handles both RTG modes and native Denise modes as a passthrough.