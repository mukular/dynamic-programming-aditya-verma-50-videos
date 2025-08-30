# Printing Longest Common Subsequence :-

# Given two sequences, print the longest subsequence present in both of them.

Example:

LCS for input Sequences “ABCDGH” and “AEDFHR” is “ADH” of length 3. 

```cpp

// Write whole LCS code then do this

int i = m;
int j = n;

while(i > 0 && j > 0)
{
    if(a[i-1] == b[j-1])
    {
        s.push_back(a[i-1]);
        i--;
        j--;
    }
    else
    {
        if(t[i][j-1] > t[i-1][j])
        {
            j--;
        }
        else
        {
            i--;
        }
    }
}

reverse(s.begin(), s.end());

return s;

```