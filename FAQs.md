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