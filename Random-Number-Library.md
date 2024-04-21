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

## Number distribution

By default, the library generates numbers that adhere to the user-requested range, ensuring a uniform distribution of output values.

The library generates a random number and then applies a bitwise-AND operation to adjust the number to a range that closely approximates the desired upper limit. For example, to generate a number between 0 and 100, the library initially constrains the number to the range 0-127 by zeroing the seventh bit.

If the resulting number exceeds the specified maximum (e.g., numbers 101-127 in this case), the library discards these outliers and regenerates numbers until a valid one is produced. This method ensures that all numbers within the specified range have an equal probability of occurring, providing a balanced distribution.

### ALLOW_BIAS Mode

By defining the `ALLOW_BIAS` constant, users can opt for a faster generation method at the cost of a non-uniform distribution. In this mode, if the generated number exceeds the specified maximum, the library subtracts the upper limit from this number to bring it within the desired range. While this ensures that a number is produced on each attempt—thereby increasing performance—some numbers will appear more frequently in the distribution, introducing a bias.

This mode is particularly useful in scenarios where performance is critical and a perfectly balanced distribution is less crucial.

```basic
ASM
ALLOW_BIAS
END ASM
````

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
