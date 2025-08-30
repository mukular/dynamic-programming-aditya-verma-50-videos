# Equal Sum Partition Problem :-
# Partition problem is to determine whether a given set can be partitioned into two subsets such that the sum of elements in both subsets is same.

Examples:

arr[] = {1, 5, 11, 5}

Output: true 

> The array can be partitioned as {1, 5, 5} and {11}

```cpp

int sum = 0;
for(int i = 0; i < size; i++)
{
    sum = sum + arr[i];
}

if(sum % 2 != 0)
{
    return false;
}

Now we have find that a subset exists which has sum value = sum/2 which we have done previously.
```