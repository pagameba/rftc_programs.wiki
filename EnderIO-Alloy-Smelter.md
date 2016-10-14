# EnderIO Alloy Smelter

This program is based on [generic auto-processing program](https://github.com/pagameba/rftc_programs/wiki/Generic-Auto-Processing-Program).

![AutoCrafting Program](https://github.com/pagameba/rftc_programs/blob/master/images/alloysmelter_program.png)

To get this program, copy the [code](https://raw.githubusercontent.com/pagameba/rftc_programs/master/programs/alloysmelter.json) and use ctrl-v to paste it inside a Programmer.



This program uses a setup as follows:

![AutoCrafting Setup](https://github.com/pagameba/rftc_programs/blob/master/images/autoprocessing_setup.png)

Notes:

As written, the program expects the node to be called `a`.  The control chest is on the top of the node and the alloy smelter is on the bottom.  You will need to adjust those parameters if you orient things differently.  

The program expects to get ingredients from a Storage Scanner module.  Make the module, right click on a storage scanner that has access to all your stuff, then put it in the processor.

The Processor will need a network card.  Don't forget to run `net setup <name>`.

The Processor needs only 1 or 2 CPUs for this program.

You have to allocate at least 4 inventory spots in the Processor to this program, I usually allocate 2 rows (6 spots).  You have to add a RAM card to the Processor and allocate 2 variables for this program.
