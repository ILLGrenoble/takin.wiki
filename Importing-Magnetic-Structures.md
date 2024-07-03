[Back to Contents](Home).

If you have already created a magnetic model in another magnon calculation tool, you can
alternatively try importing it using the table importer (select "Structure" -> 
"Import From Table..." in the menu):

1. Paste the list of magnetic sites in the "Magnetic Sites Table" field and select the indices of
   the columns using the spin boxes above.
2.  Paste the list of magnetic couplings in the "Magnetic Couplings Table" field and also select
   the correct column indices.
3. Click "Import Sites" and "Import Couplings" and verify that it has been correctly recognised.

## Importing From SpinW
In [SpinW](https://spinw.org) these two lists can be generated using these commands
(where *sw_obj* names the *SpinW* object):
> sw_obj.table("atom")  
> sw_obj.table("bond", [], true)

The output is not directly usable, though, you first have to remove all spaces which appear inside
the columns, for example in entries like "{ ... }", as spaces serve as column delimiters in the importer.
This can be done using the replace function in any text editor. 
(In the upcoming release, this is done automatically by checking the box "Unite Tokens" in the importer.)

Currently, you can use these column indices for importing *SpinW* tables (these may change at any time, though):
- Sites: name=0, x=3, y=4, z=5, Sx=-1, Sy=-1, Sz=-1, |S|=2,
- Couplings: name=-1, site1=10, site2=12, Δx=2, Δy=3, Δz=4, J=16, DMIx=25, DMIy=26, DMIz=27, 1-Based: checked.
