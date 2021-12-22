# Uid

We will use the 48-bit sequence portion (LSBs) of the Uuid to manage type and sequence:

## Classes

The first nibble will indicate class with varying bits allocated to type and sequence:
```
* 0x0123456789AB - Nibble Id
* 0x1A0123456789 - Class A:             16 Types with (40 bits) 1,000,000,000,000
* 0x2AB012345678 - Class B:            256 Types with (36 bits)    64,000,000,000
* 0x3ABC01234567 - Class C:          4,096 Types with (32 bits)     4,000,000,000
* 0x4ABCD0123456 - Class D:         16,384 Types with (28 bits)        64,000,000
* 0x5ABCDE012345 - Class E:      1,000,000 Types with (24 bits)        16,700,000
* 0x6ABCDEF01234 - Class F:     16,700,000 Types with (20 bits)         1,000,000
* 0x7ABCDEFA0123 - Class G:     64,000,000 Types with (16 bits)            65,536
* 0x8ABCDEFAB012 - Class H:  4,000,000,000 Types with (12 bits)             4,096
* 0x9ABCDEFABC01 - Class I: 64,000,000,000 Types with  (8 bits)               256
```
## Reservations

### Frame Sequence Processing
```
* 0x8ABCDEFA0000~0x8ABCDEFA0FFF - Class G 4,096 reserved for Frame Processing 'Titles'
* 0x4ABCD0ttt000~0x4ABCD0tttFFF - Class D 16,700,000 for 4,096 Frame Sequences per Title.
* 0x80tttsss0000~0x080tttssFFFF - Class H up to 65,536 frames per Title and Frame Sequence.
```

### Future Expansion
```
* 0x000000000000~0x0FFFFFFFFFF
* 0xA00000000000~0xFFFFFFFFFFF
```

