# Sum of subset differences :-

# Given a set of integers, the task is to divide it into two sets S1 and S2 such that the absolute difference between their sums is minimum.If there is a set S with n elements, then if we assume Subset1 has m elements, Subset2 must have n-m elements and the value of abs(sum(Subset1) – sum(Subset2)) should be minimum.

Example:

Input:  arr[] = {1, 6, 11, 5} 

Output: 1

> Explanation: Subset1 = {1, 5, 6}, sum of Subset1 = 12 Subset2 = {11}, sum of Subset2 = 11 

```cpp

// Range = sum of array elements
bool subsetSum(int arr[], int Range)
{
    // write the code
}

// Then matrix t is created
// In last row of matrix, the column index where value is true is stored in vector v(only first half values)
// Basically , the last row determines that array has given values as subset sum or not

int mn = INT_MAX;
for(int i = 0; i < v.size(); i++)
{
    mn = min(mn, Range-2*v[i]);
}
return mn;
```