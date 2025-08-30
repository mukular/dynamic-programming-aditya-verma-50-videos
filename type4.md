# 0-1 Knapsack Problem solution using Tabulation Method :-
# TOP DOWN APPROACH

## This approach is better than memoization

```cpp
// Recursive function is changed to iteration

// Declare matrix
t[n+1][W+1];

// Base condition is changed to initialization
for(int i = 0; i < n+1; i++)
{
    for(int j = 0; j < W+1; j++)
    {
        if(i == 0 || j == 0)
        {
            t[i][j] = 0;
        }
    }
}

// Baki ke code me n ki jagah i aur W ki jagah j aa jayega aur recursive call ki jagah t aa jayega
for(int i = 1; i < n+1; i++)
{
    for(int j = 1; j < W+1; j++)
    {
        if(wt[i-1] <= j)
        {
            t[i][j] = max(val[i-1] + t[i-1][j-wt[i-1]], t[i-1][j]);
        }
        else
        {
            t[i][j] = t[i-1][j];
        }
    }
}

return t[n][W];

```