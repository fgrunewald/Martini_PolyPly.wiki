#### b - generating block-copolymers
The tool can also be used to generate a block-copolymers of a custom number of blocks. This can be done by supplying multiple names via the polymer directive and multiple numbers via the n_repeat diretive. For example to generate a block-copolymer of 100 repeat units of PS and 100 repeat units of PEO the input would be:
```
polyply -polymer PS PEO -n_mon 100 100 -o PS-b-PEO.itp -linker links.itp -name PS-b-PEO
```
The above command generates a block-copolymer itp for PS and PEO each block with a length of 100 monomers. The linkage between atom 100 and 101, has to be specified in an external file here called 'links.itp'. The format is the same as for a normal itp. The only difference is that there is no '[ moleculetype ]' and '[ atoms ]' directive. It only contains the bonded parameters corresponding to the link. Of course one needs to make sure the atom numbering is correct. In the case where we just want a single bond to link the PS and PEO block the linker.itp could look like this:
```
[ bonds ]
; atom1  atom2    ref     fc
   100   101     0.33    7000
```
#### c - custom polymers itps 
PolyPly also takes custom monomer itp files, as long as they use the standard GROMACS itp file format. The itp-file has to contain all bonded parameters of one repeat unit including those with the following repeat units, if there are any. Always make sure that the output contains everything you would expect. Some example monomer.itp files can be found in the monomer_itps directory. The only difference to the library command is, that the itp file name is supplied via the -itp option as shown in the following scheme:
```
polyply -itp [name of polymer itp file] -n_mon [repeat units] -o [name of outfile] -name [name of polymer]
```
Note by supplying multiple files also custom block-copolymer can be generated. 

#### d - adding endgroups 
The program also contains an option to add endgroups to the itp-file. The itp of the endgroup has to be supplied via the '-endgroup' option. Note that you can specify two files. The first will be the endgroup at the beginning of the itp file and the second will be set at the end. If you only want to specify a special group at the end provide an empty file in the first place. 