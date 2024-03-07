# High-Performance Random Number Library 

This documentation introduces a high-performance random number generation library specifically designed for the Commodore 64, using the XC=BASIC3 programming language. This library significantly enhances the efficiency of generating random numbers, providing a speed increase of approximately 45% over the standard XC=BASIC3 random function. It includes quick limit checking for every XC=BASIC3 integer datatype: BYTE, INT, WORD, and LONG.

## Getting Started
To incorporate this library into your XC=BASIC3 project, first import it at the start of your code:

```basic
LIBRARY "lib_rnd.bas"
```

Following the import, it is essential to initialize the library by seeding the pseudorandom number generator. This initialization activates one of the 255 pseudo-random number sequences. Initialize the seed as follows:

```basic
CALL SetSeed(123)
````

You can replace 123 with any seed value of your choosing to start the sequence.

## API Reference

The library offers functions for generating random numbers across different ranges and data types. The functions available are as follows:

### Random Number Generation Functions

 - RndQByte: Fast way to generate a pseudorandom BYTE.
 - RndByte: Generates a random BYTE within a specified range (inclusive).
 - RndQWord: Fast way to generate a pseudorandom  WORD.
 - RndWord: Generates a random WORD within a specified range (inclusive).
 - RndQInt: Fast way to generate a pseudorandom  INT.
 - RndInt: Generates a random INT within a specified range (inclusive).
 - RndQLong: Fast way to generate a pseudorandom LONG.
 - RndLong: Generates a random LONG within a specified range (inclusive).

## Implementation Details

The core of this library is the AX+ Tinyrand8 assembly routine, a compact and fast 8-bit random generator with a 16-bit internal state. Generator is just 15 bytes in size, executes in 18 cycles and has a period of 59,748.

Algorithm is available at https://codebase64.org/doku.php?id=base:ax_tinyrand8

## Performance

lib_rnd.bas offers a 45% speed improvement over the standard XC=BASIC3 random function. This enhancement is particularly beneficial for applications requiring frequent random number generation.

## Usage Notes

 - Ensure to import the library and seed the random number generator at the beginning of your program.
 - When generating random numbers, select the function that best matches the required data type and range for optimal performance. Note that the specified min and max values in the range-limited functions are inclusive.
