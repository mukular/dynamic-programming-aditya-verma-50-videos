# Coin Change Problem Maximum Number of ways :-

# Given a value N, if we want to make change for N cents, and we have infinite supply of each of S = { S1, S2, .. , Sm} valued coins, how many ways can we make the change? The order of coins doesn’t matter.

Example:
for N = 4 and S = {1,2,3}, there are four solutions: {1,1,1,1},{1,1,2},{2,2},{1,3}. So output should be 4.

```cpp

// Matching :-
// wt -> coin
// W -> sum or N

// Unbounded knapsack problem

// declare a matrix
t[n+1][sum+1]  where n is size of array

// Initialise matrix as below 
  0 1 2 3 4 .... sum
0 1 0 0 0 0 .... 0
1 1
. .
. .
n 1

// change the condition below
if(coin[i-1] <= j)
{
    t[i][j] = t[i][j-coin[i-1]] + t[i-1][j];
}
else
{
    t[i][j] = t[i-1][j];
}


```