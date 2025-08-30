# Longest Common Subsequence Problem solution using Memoization :-

# Given two sequences, find the length of longest subsequence present in both of them.A subsequence is a sequence that appears in the same relative order, but not necessarily contiguous. For example, “abc”,  “abg”, “bdf”, “aeg”,  ‘”acefg”, .. etc are subsequences of “abcdefg”.

```cpp

We will make a matrix on the basis of n and m. Why n and m ?
Because n and m is changing in recursive call.

t[m+1][n+1]
// Initialise t with -1
memset(t, -1, sizeof(t));

int LCS(string x, string y, int m, int n)
{
    // base condition
    if(n == 0 || m == 0)
    {
        return 0;
    }

    if(t[m][n] != -1)
    {
        return t[m][n];
    }

    if(x[m-1] == y[n-1])
    {
        return t[m][n] = 1 + LCS(x, y, m-1, n-1);
    }
    else
    {
        return t[m][n] = max(LCS(x, y, m, n-1), LCS(x, y, m-1, n));
    }
}

```