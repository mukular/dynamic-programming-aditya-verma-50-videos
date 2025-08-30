# Evaluate Expression To True-Boolean Parenthesization Recursion :-

# Given a boolean expression with following symbols.
# Symbols 'T' --- true 'F' --- false    

# And following operators filled between symbols
# Operators
# &   ---boolean AND
# |   --- boolean OR
# ^   --- boolean XOR 

# Count the number of ways we can parenthesize the expression so that the value of expression evaluates to true.

Example:

Input: symbol[]    = {T, F, T}, 
       operator[]  = {^, &}

Output: 2

> The given expression is "T ^ F & T", it evaluates true in two ways "((T ^ F) & T)" and "(T ^ (F & T))"

```cpp

int solve(string s, int i, int j, bool isTrue)
{
    if(i > j)
    {
        return false;
    }
    if(i == j)
    {
        if(isTrue == true)
        {
            return s[i] == 'T';
        }
        else
        {
            return s[i] == 'F';
        }
    }

    for(int k = i+1; k <= j-1; k = k + 2)
    {
        int lt = solve(s, i, k-1, true);
        int lf = solve(s, i, k-1, false);
        int rt = solve(s, k+1, j, true);
        int rf = solve(s, k+1, j, false);

        if(s[k] == '&')
        {
            if(isTrue == true)
            {
                ans = ans + lt*rt;
            }
            else
            {
                ans = ans + lf*rt + lf*rf + lt*rf;
            }
        }
        else if(s[k] == '|')
        {
            if(isTrue == true)
            {
                ans = ans + lt*rt + lt*rf + lf*rt;
            }
            else
            {
                ans = ans + lf*rf;
            }
        }
        else if(s[k] == '^')
        {
            if(isTrue == true)
            {
                ans = ans + lf*rt + lt*rf;
            }
            else
            {
                ans = ans + lt*rt + lf*rf;
            }
        }

    }

    return ans;

}

```