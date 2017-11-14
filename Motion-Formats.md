Motion files can be decoded using [Bayonetta mot.bt](https://github.com/Kerilk/bayonetta_tools/blob/master/binary_templates/Bayonetta%20mot.bt) and [Bayonetta 2 mot.bt](https://github.com/Kerilk/bayonetta_tools/blob/master/binary_templates/Bayonetta%202%20mot.bt).

Bayonetta motion files encode skeletal animation data for a given model or model family, meaning models that share a common skeleton. Each animation is defined for a set number of frames.

Nine values per bone and per frame can be encoded (a tenth seems to be possible but is never found) each is associated to an index (6 is the unused index). These values are:

|index|value                    |
|-----|-------------------------|
|0    | translation along axis 0|
|1    | translation along axis 1|
|2    | translation along axis 2|
|3    | rotation around axis 0  |
|4    | rotation around axis 1  |
|5    | rotation around axis 2  |
|7    | scaling along axis 0    |
|8    | scaling along axis 1    |
|9    | scaling along axis 2    |

When a triplet is not present its default value is used. Translations have parent relative offset as default value. Rotations have 0.0 as default values. Scaling values have a default value of 1.0.

Values can be encoded in a number of ways ranging from one float value per frame to key-frame interpolated data using half floats.

Motion files use a special type of half floats that will be referenced as **pghalf**: they are IEEE floats with 1 bit sign, 6 bit exponent, 9 bit significand and a bias of 47. Using ruby they can be easily decoded thanks to the [float-formats](https://github.com/jgoizueta/float-formats) gem.
```ruby
require 'float-formats'
Flt::IEEE.binary :IEEE_binary16_pg, significand: 9, exponent: 6, bias: 47
Flt::IEEE.binary :IEEE_binary16_pg_BE, significand: 9, exponent: 6, bias: 47, endianness: :big_endian
# Reading from binary data
f = Flt::IEEE_binary16_pg::from_bytes("\x00\x5e")
val = f.to(Float) # val == 1.0
g = Flt::IEEE_binary16_pg_BE::from_bytes("\x5e\x00")
val2 = g.to(Float) # val2 == 1.0
# Writing to binary data
h = Flt::IEEE_binary16_pg::new(1.0)
s = h.to_bytes # s == "\x00\x5e"
```

A c++ decoder can also be found here: [Bayonetta noesis plugin](https://github.com/Kerilk/noesis_bayonetta_pc/blob/9f9dc1932c8c857d5c193934075df981e0240b01/bayonetta_pc/bayonetta_pc.cpp#L544).

Formats are slightly different between Bayonetta and Bayonetta 2 so each one will be presented individually.