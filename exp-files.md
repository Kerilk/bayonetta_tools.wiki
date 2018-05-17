exp files are the second animation related files, together with mot files. They can be read by using the binary templates [Bayonetta exp.bt](https://github.com/Kerilk/bayonetta_tools/blob/master/binary_templates/Bayonetta%20exp.bt), [Bayonetta WiiU exp.bt](https://github.com/Kerilk/bayonetta_tools/blob/master/binary_templates/Bayonetta%20WiiU%20exp.bt) and [Bayonetta 2 exp.bt](https://github.com/Kerilk/bayonetta_tools/blob/master/binary_templates/Bayonetta%202%20exp.bt).

They go together with a model and define procedural animations of bones that are not referenced in motion files. For instance the animation of cut-scene neck bones (197, 198 and 199) are replicated from the game neck bones (4, 5 and 6).
Another example are hip joints, where two bones are located for each leg. One of those bones is animated based on the other's animation.

Bayonetta and Bayonetta 2 greatly differ in their implementation as Bayonetta defines a restrictive set of operators while Bayonetta 2 offers a vastly more flexible system which encodes mathematical expressions and interpolation based transformation functions.

# Bayonetta 1 exp Format