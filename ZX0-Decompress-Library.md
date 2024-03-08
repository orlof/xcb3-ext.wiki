
# ZX0 Decompress Library

## Overview

The `lib_zx0.bas` library provides functionality to decompress ZX0 compressed data on the Commodore 64 platform. It is designed for use with XC=Basic3. This library allows developers to efficiently decompress data within their XC=Basic3 programs, making it especially useful for applications that need pack music, graphics or level data into C64 memory.

## Importing the Library

To use the `lib_zx0.bas` library in your XC=Basic3 program, you must first import it using the following statement at the beginning of your code:

```basic
LIBRARY "lib_zx0.bas"
```

## Zero-Page Requirements

The library requires four zero-page words to function correctly. These are reserved using XC=Basic3's FAST type modifiers by default. However, you can bind these variables to any zero-page addresses available in your program using XC=Basic3's @ modifier.

Default Zero-Page Variables Declaration
```basic
' Define available zero-page addresses for variables
DIM _SrcAddr AS WORD FAST
DIM _DstAddr AS WORD FAST
DIM _Length AS WORD FAST
DIM _Offset AS WORD FAST
```

These zero-page variables are only used during the decompression process and can be freely utilized for other purposes between decompression operations.

## API Interface

### DecompressZX0

```basic
SUB DecompressZX0(SrcAddr AS WORD, DstAddr AS WORD) STATIC SHARED
```

#### Parameters
 - SrcAddr (WORD): The source address in memory where the compressed data is located.
 - DstAddr (WORD): The destination address in memory where the decompressed data should be written.

#### Description

The DecompressZX0 subroutine decompresses data compressed with the ZX0 algorithm. It reads the compressed data from the specified source address and writes the decompressed data to the specified destination address.

## Usage Example

To decompress data with `lib_zx0.bas`, ensure you have declared and configured the zero-page variables as described. Then, simply call DecompressZX0 with the appropriate source and destination addresses:

```basic
INCLUDE "lib_zx0.bas

CALL DecompressZX0(SidBin, $1000)

SidBin:
INCBIN "MySid.bin"
```

This will decompress the data from SidBin to $1000 using the ZX0 algorithm.
