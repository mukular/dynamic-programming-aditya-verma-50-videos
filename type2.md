# 0-1 Knapsack Problem solution using recursion(Overlapping Subproblems) :-

## Example: Given weights and values of n items, put these items in a knapsack of capacity W to get the maximum total value in the knapsack. In other words, given two integer arrays val[0..n-1] and wt[0..n-1] which represent values and weights associated with n items respectively. Also given an integer W which represents knapsack capacity, find out the maximum value subset of val[] such that sum of the weights of this subset is smaller than or equal to W. You cannot break an item, either pick the complete item, or don’t pick it (0-1 property).

```cpp

int knapsack(int wt[], int val[], int W, int n)
{
    if(n == 0 || W == 0)
    {
        return 0;
    }

    if(wt[n-1] <= W)
    {
        return max(val[n-1] + knapsack(wt, val, W-wt[n-1], n-1), knapsack(wt, val, W, n-1));
    }
    else if(wt[n-1] > W)
    {
        return knapsack(wt, val, W, n-1);
    }
}

```