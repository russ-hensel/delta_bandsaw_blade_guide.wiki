# The model  
``` 
Basically I made a bunch of bodies then did a fusion.

b_for_set_screw
	pad of cylinder with axial hole - this will hold the set screw 	
 
b_block_guide
	pad of hollow rectangle, hold the blade blocks ( like cool blocks )
	set screw is at right angle to it and holds the block in place
 
b_both_guide

	**bool_both_guides 
		a boolean of clones of b_for_set screw and b_block guide this 
		is one of the two block holders required
	
	*p_hex_head
		pockets out a hex hole for a steel nut to be used with the set screw.
 
b_stem
	a pad that forms the stem that goes into the bandsaw holder for the blad guide
	
b_link
	a pad that is used to link the two haves of the guide and the stem together 
 
com_full_object
 
	fill_full_object
		fillet of the full object -- this is what you should print
 
	slicer 
		cuts out a section for test sizing 
	
 
``` 	
	
# Workflow for modification	 
	
*  Model is highly parametric, mostly you just go in and modify the sketches.
*  Chamfer may go bad and need to be redone, should be a quick but manual process do this last.
*  Mesh and export the stl.	
	
	
	
	