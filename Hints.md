# Tips
If you want to enlarge core.img size ,should change 3 places
1. Makefile
   1. To change `dd` seek option size.
2. booter/loader.s
   1. when loading kernel.bin arguments.
   2. when loading font.bin start address lba.