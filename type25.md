# Given two strings X and Y, print the shortest string that has both X and Y as subsequences. If multiple shortest supersequence exists, print any one of them.

Examples:

Input: X = "AGGTAB",  Y = "GXTXAYB"

Output: "AGXGTXAYB" OR "AGGXTXAYB" 
OR Any string that represents shortest
supersequence of X and Y

Input: X = "HELLO",  Y = "GEEK"

Output: "GEHEKLLO" OR "GHEEKLLO"
OR Any string that represents shortest 
supersequence of X and Y

```cpp

// change this code in print longest common subsequence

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
            s.push_back(b[j-1]);
            j--;
        }
        else
        {
            s.push_back(a[i-1]);
            i--;
        }
    }
}

while(i > 0)
{
    s.push_back(a[i-1]);
    i--;
}

while(j > 0)
{
    s.push_back(b[j-1]);
    j--;
}

```