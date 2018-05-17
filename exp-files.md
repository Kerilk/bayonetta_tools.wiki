exp files are the second animation related files, together with mot files. They can be read by using the binary templates [Bayonetta exp.bt](https://github.com/Kerilk/bayonetta_tools/blob/master/binary_templates/Bayonetta%20exp.bt), [Bayonetta WiiU exp.bt](https://github.com/Kerilk/bayonetta_tools/blob/master/binary_templates/Bayonetta%20WiiU%20exp.bt) and [Bayonetta 2 exp.bt](https://github.com/Kerilk/bayonetta_tools/blob/master/binary_templates/Bayonetta%202%20exp.bt).

They go together with a model and define procedural animations of bones that are not referenced in motion files. For instance the animation of cut-scene neck bones (197, 198 and 199) are replicated from the game neck bones (4, 5 and 6).
Another example are hip joints, where two bones are located for each leg. One of those bones is animated based on the other's animation.

Bayonetta and Bayonetta 2 greatly differ in their implementation as Bayonetta defines a restrictive set of operators while Bayonetta 2 offers a vastly more flexible system which encodes mathematical expressions and interpolation based transformation functions.

# Bayonetta Format
## Header
Every exp file starts with a 16 byte header:

|offset|size|c type  |description        |
|------|----|--------|-------------------|
|0x00  |4   |char[4] | "exp\x00"         |
|0x04  |2   |int32_t | unknown (unused?) |
|0x08  |4   |uint32_t| records offset    |
|0x0C  |4   |uint32_t| record count      |

## Records
Records of 20 bytes follow at the offset specified in the header and with the given count. They are tightly packed.

|offset|size|c type  |description        |
|------|----|--------|-------------------|
|0x00  |2   |int16_t | unknown (flags)   |
|0x02  |2   |int16_t | bone index        |
|0x04  |1   |int8_t  | animation track   |
|0x05  |1   |int8_t  | entry type        |
|0x06  |1   |int8_t  | unknown           |
|0x07  |1   |int8_t  | unknown           |
|0x08  |4   |int32_t | unknown           |
|0x0C  |4   |uint32_t| entry offset      |
|0x10  |4   |int32_t | unknown           |
# Bayonetta 2 Format
