# Longest Common Substring(Dynamic Programming) :-

# Given two strings ‘X’ and ‘Y’, find the length of the longest common substring.

Examples:

Input : X = “GeeksforGeeks”, Y = “GeeksQuiz”

Output : 5

> The longest common substring is “Geeks” and is of length 5.

```cpp

// change the condition as below :-
if(x[i-1] == y[j-1])
{
    t[i][j] = t[i-1][j-1] + 1;
}
else
{
    t[i][j] = 0;
}

// at last we have to return the max value in the matrix

```