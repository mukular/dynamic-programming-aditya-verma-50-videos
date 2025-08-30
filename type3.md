# 0-1 Knapsack Problem solution using Memoization :-
## Knapsack Memoization code requires only 3 changes in Knapsack Recursion code.

We make a 2d matrix. Now what's the size of it?
Check recursive function wherever you have written. 
Matrix is made on those inputs which are changed.
Let's matrix is t

int t[n+1][W+1]

// Initialise all elements of matrix with -1.

memset(t, -1, sizeof(t));

```cpp

// Let's say n <= 100 && W <= 1000

int t[102][1002];
memset(t, -1, sizeof(t))

int knapsack(int wt[], int val[], int W, int n)
{
    if(n == 0 || w == 0)
    {
        return 0;
    }

    if(t[n][W] != -1)
    {
        return t[n][W];
    }

    if(wt[n-1] <= W)
    {
        return t[n][W] = max(val[n-1] + knapsack(wt, val, W-wt[n-1], n-1), knapsack(wt, val, W, n-1));
    }
    else if(wt[n-1] > W)
    {
        return t[n][W] = knapsack(wt, val, W, n-1);
    }
}


```