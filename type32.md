# Palindrome Partitioning using Recursion :-

# Given a string, a partitioning of the string is a palindrome partitioning if every substring of the partition is a palindrome.

# We have to find minimum partition.

Example:

“aba|b|bbabb|a|b|aba” is a palindrome partitioning of “ababbbabbababa”.

```cpp

int solve(string s, int i, int j)
{
    if(i >= j)
    {
        return 0;
    }
    if(isPalindrome(s, i, j))  // isPalindrome checks string is palindrome or not (khud likh lena yeh function)
    {
        return 0;
    }

    int mn = INT_MAX;
    for(int k = i; k <= j-1; k++)
    {
        int temp = 1 + solve(s, i, k) + solve(s, k+1, j);
        if(temp < mn)
        {
            mn = temp;
        }
    }

    return mn;
}

int main()
{
    ans = solve(s, 0, s.length-1);
}

```