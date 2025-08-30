# Longest Repeating Subsequence :-

# Given a string, print the longest repeating subsequence such that the two subsequence don’t have same string character at same position, i.e., any i’th character in the two subsequences shouldn’t have the same index in the original string.

Example:

Input: str = "aab"

Output: "a"

> The two subsequence are 'a'(first) and 'a' (second). Note that 'b' cannot be considered as part of subsequence as it would be at same index in both.

```cpp

// change the following code in LCS(str, str)

if(a[i-1] == b[j-1] && i != j)
{
    t[i][j] = t[i-1][j-1] + 1;
}
else
{
    t[i][j] = max(t[i][j-1], t[i-1][j]);
}

```