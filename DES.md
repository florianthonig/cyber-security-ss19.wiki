# Data encryption standard

DES, which stands for “Data encryption standard”, is an ecnryption algorithm made by the NSA and used by the united states in the late 1970s. It is a block cipher which means that it operates on blocks of data. Comapred to modern algorithms like RSA or AES, DES is not secure anymore. To make it more secure 3 keys can be used instead of 1. This extension is called 3DES.

### The steps

To Programm the DES algorithm we need to perform some steps on the given data and some steps on the given key. First of all, lets take a look at the key.

### The key

The given key is 64 bitwide. In most implementations, the last 8 bits are used as parity bits. So effectively we only got 56 bits for the key. As mentioned above, DES is a block cipher, so we operate on blocks. These blocks have a size of 32 bits. So one might think we need to halve the keylength. This is only partly true. We actually need 48 bits. Why? I will show you in the data part below. But lets now continue with the key manipulation. First we permutate the key by splitting it into two 28 bit keys, called the C-Block and the D-Block. The used permutation is shown below.
```
    CBlockValues[] = {57,49,41,33,25,17,9,1,
                      58,50,42,34,26,18,10,2,
                      59,51,43,35,27,19,11,3,
                      60,52,44,36};

    DBlockValues[] = {63,55,47,39,31,23,15,7,
                      62,54,46,38,30,22,14,6,
                      61,54,45,37,29,21,13,5,
                                  28,20,12,4};
```
Each value stands for the bit of the 56-bit long key we want to have at the new blocks n-th position. So the C-Block would have the 57th bit of the key at its first position, then the 49th bit at its second position and so on. If you take a close look, you can see that the numbers follow an order. The first number in each row of the CBlockValues is increasing.

So what is next? We combine these two to one Key by simply writing the D-Block behind the C-Block. This result is our unshorted 48-Bit key. This is the 0th key for every following operation. Why did I call it the 0th key? Because DES encrypts the data 16 times witht the same algorithm but with different keys. So we actually need 16 keys. But the other 15 are easy to get. We simply rotate the 0th key cyclic to the left. So if there is a 0 at the most left position, the next step it will be at the most right position. We rotate it each round by an ammount read from the following table:
```
    ShiftValue[] = { 1, 1, 2, 2, 2, 2, 2, 2, 1, 2, 2, 2, 2, 2, 2, 1 };
```
This sums up to 28 and rotates the key exactly one time to the left.

### The data

Now that we got ourselves 16 keys, we need to encrypt the data block of 64-bits. Our first step is to permutate the 64 bits into two 32-bit blocks, called L-Block and R-Block. We use the permutation table below. These work the same as the ones described at the key section.
```
    LBlockInitialPermutation[] =
    {
      58, 50, 42, 34, 26, 18, 10, 2,
      60, 52, 44, 36, 28, 20, 12, 4,
      62, 54, 46, 38, 30, 22, 14, 6,
      64, 56, 48, 40, 32, 24, 16, 8
    };

    RBlockInitialPermutation[] =
    {
      57, 49, 41, 33, 25, 17, 9, 1,
      59, 51, 43, 35, 27, 19, 11, 3,
      61, 53, 45, 37, 29, 21, 13, 5,
      63, 55, 47, 39, 31, 23, 15, 7
    };
```
Again, if you look closely, you can see that the values have a connection to each other. From right to left in each row, they grow by 8.

Before I describe the next step, lets take a look back. The key is 48-bits long and we got ourselves two 32-bit blocks. So before we can actually do anything, we must get a 48-bit block of data. Instead of permutating or randomising things, the next step is to expand one of the blocks. This block is the R-Block. The L-Block will mostly be unchanged for every one of the 16 rounds (more about that later). We expand the R-Block to 48 Bits using the following table:
```
    ExpandPermutation[] =
    {
      32,1,2,3,4,5,
      4,5,6,7,8,9,
      8,9,10,11,12,13,
      12,13,14,15,16,17,
      16,17,18,19,20,21,
      20,21,22,23,24,25,
      24,25,26,27,28,29,
      28,29,30,31,32,1
    };
```
Again, the values follow a given order. Every 4th bit is duplicated at the n+2nd position from its current one and every 5th bit is duplicated at the n-2nd position from its current position. As complicated as this may sound the table shows it in a more understandable way. After this expansion, the new R-Block has 48 bits. The next step is to XOR the expanded R-Block with the key for this round. Now we got ourselves a 48-bit block of data. But how do we reduce this to 32 bits again? Thats actually quite simple: We use substitution boxes. What are those? Well, to put it simple: We take 6 bits of our 48-bits block and substitute them with 4 bits of the substitution box. The substitution boxes (called s-boxes for short) look like this:
```
    S1[4][16] = {{14,4,13,1,2,15,11,8,3,10,6,12,5,9,0,7},
                 {0,15,7,4,14,2,13,1,10,6,12,11,9,5,3,8},
                 {4,1,14,8,13,6,2,11,15,12,9,7,3,10,5,0},
                 {15,12,8,2,4,9,1,7,5,11,3,14,10,0,6,13}};

    S2[4][16] = {{15,1,8,14,6,11,3,4,9,7,2,13,12,0,5,10},
                 {3,13,4,7,15,2,8,14,12,0,1,10,6,9,11,5},
                 {0,14,7,11,10,4,13,1,5,8,12,6,9,3,2,15},
                 {13,8,10,1,3,15,4,2,11,6,7,12,0,5,14,9}};

    S3[4][16] = {{10,0,9,14,6,3,15,5,1,13,12,7,11,4,2,8},
                 {13,7,0,9,3,4,6,10,2,8,5,14,12,11,15,1},
                 {13,6,4,9,8,15,3,0,11,1,2,12,5,10,14,7},
                 {1,10,13,0,6,9,8,7,4,15,14,3,11,5,2,12}};

    S4[4][16] = {{7,13,14,3,0,6,9,10,1,2,8,5,11,12,4,15},
                 {13,8,11,5,6,15,0,3,4,7,2,12,1,10,14,9},
                 {10,6,9,0,12,11,7,13,15,1,3,14,5,2,8,4},
                 {3,15,0,6,10,1,13,8,9,4,5,11,12,7,2,14}};

    S5[4][16] = {{2,12,4,1,7,10,11,6,8,5,3,15,13,0,14,9},
                 {14,11,2,12,4,7,13,1,5,0,15,10,3,9,8,6},
                 {4,2,1,11,10,13,7,8,15,9,12,5,6,3,0,14},
                 {11,8,12,7,1,14,2,13,6,15,0,9,10,4,5,3}};

    S6[4][16] = {{12,1,10,15,9,2,6,8,0,13,3,4,14,7,5,11},
                 {10,15,4,2,7,12,9,5,6,1,13,14,0,11,3,8},
                 {9,14,15,5,2,8,12,3,7,0,4,10,1,13,11,6},
                 {4,3,2,12,9,5,15,10,11,14,1,7,6,0,8,13}};

    S7[4][16] = {{4,11,2,14,15,0,8,13,3,12,9,7,5,10,6,1},
                 {13,0,11,7,4,9,1,10,14,3,5,12,2,15,8,6},
                 {1,4,11,13,12,3,7,14,10,15,6,8,0,5,9,2},
                 {6,11,13,8,1,4,10,7,9,5,0,15,14,2,3,12}};

    S8[4][16] = {{13,2,8,4,6,15,11,1,10,9,3,14,5,0,12,7},
                 {1,15,13,8,10,3,7,4,12,5,6,11,0,14,9,2},
                 {7,11,4,1,9,12,14,2,0,6,10,13,15,3,5,8},
                 {2,1,14,7,4,10,8,13,15,12,9,0,3,5,6,11}};
```
We got 8 boxes. Each of them transforms 6 bits into 4. 6*8=48 and 6*4=32. Simple math but effective. Without this step DES would be easy to break. We would basicly have a so called One-Time-Pad but with only 64 repeating bits. But how do we exchange our bits? Well, lets say we got “100110” as the first 6 bit value. Now we take the first and the last bit, so “10” and the bits in the middle, so “0011” and use these to index a value in the array. “10” translates to 2 (reading right to left). So we are in the next to last row of the first s-Box (we start counting at 0 when talking about row numbers). Now we use the middle part to determine the value. “0011” is 3 in decimal. So we want the 3rd value (again, starting with 0!). The 3rd value in the 2nd row is 8. So we substitute “100110” (38) with “1000” (8). We repeat this for each set of 6-bit values. Each with its own s-Box. After we finish this step, we XOR the resulting 32-bit block with the L-Block. The result is then saved in the R-Block. But before we save it there, we need to store the unchanged R-Block in the L-Block. This means, that the L-Block of the 2nd round is the R-Block of the first round etc. We repeat these steps 16 times. When everything was done correctly, we then have a R-Block and a L-Block with 32-bits. We then reverse their order (we create a RL-Block if you want) and use an inverse permutation of the one we used in the beginning.
```
    InverseInitialPermutation[] =
    {
      40, 8, 48, 16, 56, 24, 64, 32,
      39, 7, 47, 15, 55, 23, 63, 31,
      38, 6, 46, 14, 54, 22, 62, 30,
      37, 5, 45, 13, 53, 21, 61, 29,
      36, 4, 44, 12, 52, 20, 60, 28,
      35, 3, 43, 11, 51, 19, 59, 27,
      34, 2, 42, 10, 50, 18, 58, 26,
      33, 1, 41, 9, 49, 17, 57, 25
    };
```
After this step we got ourselves a 64-bit block of encrypted data.

## Decrypting

This sounded like a lot of work and makes one think decryption will be a mess as well. But in fact it isnt. The way this algorithm was set up is that the decryption is an inverse encryption. All we have to do is to rotate the key in the other direction (so a cyclic right shift) using the following table:
```
    DecryptShiftValue[] = {0,1,2,2,2,2,2,2,1,2,2,2,2,2,2,1};
```
This is it. There is nothing more to it.

## The result (an example)

If we use the input (in hexadecimal)
```
    8787878787878787
```
and the key (in hexadecimal)
```
    0E329232EA6D0D73
```
we get the encrypted text
```
    0000000000000000
```
This is an easy way to check if your algorithm works.
