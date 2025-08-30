# Matrix Chain Multiplication using Recursion :-

# Given a sequence of matrices, find the most efficient way to multiply these matrices together. The problem is not actually to  perform the multiplications, but merely to decide in which order to perform the multiplications. 

```cpp

int solve(int arr[], int i, int j)
{
    if(i >= j)
    {
        return 0;
    }   

    int mn = INT_MAX;
    for(int k = i; k <= j-1; k++)
    {
        int tempAns = solve(arr, i, k) + solve(arr, k+1, j) + (arr[i-1]*arr[k]*arr[j]);

        if(temp < mn)
        {
            mn = temp;
        }
    }

    return mn;
}

int main()
{
    // arr is array
    // n is array size
    ans = solve(arr, 1, n-1)
}

```