Polyply also offers the possibility to grow polymers into existing systems or generate a single polymer chain. To indicate that a structure needs to be generated supply the -env flag with one of the system classifications defined as follows:

option  | result
--------| ------------------------------------------------------------------------------------------
vac     | single chain in vacuum
sol     | single chain in solution supplied via '-sys' option
bilayer | a PEGylated lipid is grown on a random DOPE lipid in a bilayer supplied by -sys option

Furthermore a full GROMACS topology file with all necessary itp-files needs to be provided via the -p option, as you would do for a grompp command. Note that the name of the polymer needs to be provided via the '-name' option and has to be the exact same name as in the topology file. The topology file needs to contain all environment molecules plus the polymer. Furthermore the atom definitions are read from the gro-file. Thus you'll need to provide a '.gro' file with all matching atom names. The program cannot do magic, but we work hard on improving this feature to make it more easy to use. 
```
polyply -env [ vac, bilayer, sol] -p [topfile] -o [outfile] -name [name of polymer] -sys [system structure file]
```
Check out the example section for more details on bilayer systems. 