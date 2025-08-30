# Coin Change Problem Minimum Numbers of coins :-

# Given a value V, if we want to make change for V cents, and we have infinite supply of each of C = { C1, C2, .. , Cm} valued coins, what is the minimum number of coins to make the change?

Example:

Input: coin[] = {25, 10, 5}, V = 30

Output: Minimum 2 coins required

> We can use one coin of 25 cents and one of 5 cents 

```cpp

// Matching :-
wt -> coin
W -> sum or V

// Declare matrix
t[n+1][sum+1] where n is size of array

// Initialise matrix

  0 1 2 3 ... sum
0
1
2
.
.
n

```