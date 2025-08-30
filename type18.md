# Longest Common Subsequence Problem solution using TOP DOWN APPROACH :-

# Given two sequences, find the length of longest subsequence present in both of them.A subsequence is a sequence that appears in the same relative order, but not necessarily contiguous. For example, “abc”,  “abg”, “bdf”, “aeg”,  ‘”acefg”, .. etc are subsequences of “abcdefg”.

**Important :-**
Why We need to omit recursive calls totally. Because it may happen that many recursive calls may be posssible and stack gets full. Then an error occur named stackoverflow.

```cpp

int t[m+1][n+1];

for(int i = 0; i < m+1; i++)
{
    for(int j = 0; j < n+1; j++)
    {
        if(i == 0 || j == 0)
        {
            t[i][j] = 0;
        }
    }
}


for(int i = 1; i < m+1; i++)
{
    for(int j = 1; j < n+1; j++)
    {
        if(x[i-1] == y[j-1])
        {
            t[i][j] = 1 + t[i-1][j-1];
        }
        else
        {
            t[i][j] = max(t[i-1][j], t[i][j-1]);
        }
    }
}

return t[m][n];

```