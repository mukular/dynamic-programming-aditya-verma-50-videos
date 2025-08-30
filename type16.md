# Longest Common Subsequence Problem solution using recursion :-

# Given two sequences, find the length of longest subsequence present in both of them.A subsequence is a sequence that appears in the same relative order, but not necessarily contiguous. For example, “abc”,  “abg”, “bdf”, “aeg”,  ‘”acefg”, .. etc are subsequences of “abcdefg”.

```cpp

int LCS(string x, string y, int n, int m)
{
    // base condition
    if(n == 0 || m == 0)
    {
        return 0;
    }

    if(x[n-1] == y[m-1])
    {
        return 1 + LCS(x, y, n-1, m-1);
    }
    else
    {
        return max(LCS(x, y, n, m-1), LCS(x, y, n-1, m));
    }
}

```