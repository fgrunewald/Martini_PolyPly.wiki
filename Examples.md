Here we present some examples on how to use polyply. The examples cover the generation of PEGylated bilayers, block-copolymers and regular PEO chains. If you use any of these compounds please cite reference 1. All required files for these examples can also be found in the polyply/examples folder. 

## single PEO decamer
To generate an itp file for any of the polymers you can simply select the polymer by supplying the abbreviation force-field and version separated by a period (i.e. abbrv.forcefield.version). All available polymers can be seen by running `polyply -lib`. To generate a decamer of PEO simply supply the following command:
```
polyply -polymer PEO.martini.2 -name PEO -n_mon 10 -o PEO.itp
```
Note that the name of the polymer by default is just 'polymer', but can be changed using the -name option. The output file can be named using the -o option. Polyply can also be used to generate a single chain. To do so you'll need to supply a full top file and the type of the environment, which can either be vacuum (i.e. vac), bilayer (i.e. bilayer) or solution (i.e. sol). If you use the solvent or bilayer option you'll need to supply a structure file with the solvent or bilayer; the use of this option will be demonstrated in the next two examples. For now to generate a single PEO chain in vacuum simply use:   
```
polyply -p ../system.top -o out.gro -env vac -name PEO
```
The topology file can be as simple as this:
```
#include "../martini.itp"
#include "PEO.itp"
[ system ]
test
[ molecules ]
PEO 1
```
## OH terminated PEO
Next we will generate a OH terminated decamer of PEO. According to the MARTINI mapping we need 9 PEO repeat units and two SP2 end-group beads representing CH2OH (see ref. 1 for more details). The end-groups are supplied via itp files as well. In the simple case of one bead the SP2.itp file looks like:
```
[ atoms ]
1   SP2   1  PEO  CH2OH   1  0.000  45
[ bonds ]
  1   2   1       0.2800   7000.00
[ angles  ]
1   2   3    2    140.0     25.00

```
Using these itp-files one simply needs to supply them twice using the -endgroup option in the following fashion:
```
polyply -polymer PEO.martini.2 -name PEO -n_mon 9 -o PEO.itp -endgroup SP2.itp SP2.itp
```
Generation of the single chain in vacuum proceeds as beforehand: 
```
polyply -p ../system.top -o out.gro -env vac -n_mon 9 -name PEO
```

## PEGylated bilayer
In this example we'll generate a single PEO chain on top of a bilayer of DPPC, which we will generate using insane (see ref. 2). To generate the bilayer use:
```
insane -o bilayer.gro -p topol.top -l DPPC:20 -l DOPE:1 -salt 0 -sol W -x 4 -y 4 -z 15
```
Next we need to generate the itp-file of the PEGylated lipids. The PEGylated lipid itp-file is a composite of a DOPE lipid tail and a PEO chain attached to it. However, one charged bead needs to be changed. Thus we use a special lipid itp-file called PEL_lipid.martini.2 . In order to generate any composite of polymers one can simply supply a series of names to '-polymer' and add a special file, which contains all the bonded terms that connect the parts. In this case we simply use a bond to connect the PEO tail to the lipid. The command is the following:
```
polyply -polymer PEL_lipid.martini.2 PEO.martini.2 -n_mon 1 15 -o 5_PEL.itp -name PEL -links links.itp -endgroup dum.itp SP2.itp
```

```
gmx grompp -f ../min.mdp -p topol.top -c bilayer.gro
gmx mdrun
```

```
polyply -env bilayer -lipid DOPE -sys confout.gro -p system.top -name PEL -sol W -o PEGylated_bilayer.gro
```
# References
1. F. Grunewald, G. Rossi, A.H. De Vries, S.J. Marrink, L. Monticelli. A Transferable MARTINI Model of Polyethylene Oxide. JPCB, 2018, online. doi:10.1021/acs.jpcb.8b04760
2. T. A. Wassenaar, H. I. Ingólfsson, R. A. Böckmann, D. P. Tieleman, S. J. Marrink Computational lipidomics with insane: a versatile tool for generating custom membranes for molecular simulations. JCTC. 2015 Apr 24;11(5):2144-55. 