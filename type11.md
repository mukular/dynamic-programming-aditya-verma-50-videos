# Unbounded Knapsack(Repetition of items allowed) :-

# Given a knapsack weight W and a set of n items with certain value val and weight wt, we need to calculate minimum amount that could make up this quantity exactly. This is different from classical Knapsack problem, here we are allowed to use unlimited number  of instances of an item.

Examples:

Input : W = 100,
       val[]  = {1, 30}
       wt[] = {1, 50}

Output : 100

> There are many ways to fill knapsack. 1) 2 instances of 50 unit weight item. 2) 100 instances of 1 unit weight item. 3) 1 instance of 50 unit weight item and 50instances of 1 unit weight items.We get maximum value with option 2.

```cpp

// baki code 0-1 knapsack jaisa h bas yeh change kar dena condition me

if(wt[i-1] <= j)
{
    t[i][j] = max(val[i-1] + t[i][j-wt[i-1]], t[i-1][j]);
}
else
{
    t[i][j] = t[i-1][j];
}

```