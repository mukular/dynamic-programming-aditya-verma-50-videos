# Matrix Chain Multiplication using Memoization :-

# Given a sequence of matrices, find the most efficient way to multiply these matrices together. The problem is not actually to perform the multiplications, but merely to decide in which order to perform the multiplications. 

```cpp

// let's say n < 1000

int static t[1001][1001];

int solve(int arr[], int i, int j)
{
    if(i >= j)
    {
        return 0;
    }   

    if(t[i][j] != -1)
    {
        return t[i][j];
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

    return t[i][j] = mn;
}

int main()
{
    memset(t, -1, sizeof(t));
    // arr is array
    // n is array size
    ans = solve(arr, 1, n-1)
}


```