# Evaluate Expression To True-Boolean Parenthesization Memoized :-

# Given a boolean expression with following symbols.
# Symbols
# 'T' --- true 
# 'F' --- false 
# And following operators filled between symbols
# Operators
# &   --- boolean AND
# |   --- boolean OR
# ^   --- boolean XOR 
# Count the number of ways we can parenthesize the expression so that the value of expression evaluates to true.

Example:

Input: symbol[]    = {T, F, T}, 
       operator[]  = {^, &}

Output: 2

>The given expression is "T ^ F & T", it evaluates true in two ways "((T ^ F) & T)" and "(T ^ (F & T))"

```cpp

unordered_map<string, int> mp;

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

    string temp = to_string(i);
    temp.push_back(' ');
    temp.append(to_string(j));
    temp.push_back(' ');
    temp.append(to_string(isTrue));

    if(mp.find(temp) != mp.end())
    {
        return mp[temp];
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

    return mp[temp] = ans;

}


```

```cpp

// comment section me kisi ne kaha tha ki unordered_map se TLE aa jayega toh 3D matrix use karo. Toh ek pranni ne solution code diya neeche wala 

// Note: The answer can be large, so return it with modulo 1003

#include <iostream>
#include <cstring>
using namespace std;

// Better use 3D Matrix cuz we don't have to iteratively search in the matrix as we are doing with Map.
int dp[1001][1001][2]; //for storing every sub-problems ans.(Memoization)

int TBP(string s, int i, int j, bool output) // here boolean output is the subproblem expression o/p
{
    if(dp[i][j][output] != -1)
        return dp[i][j][output];


    if(i>j) //invalid i/p
        return dp[i][j][output] = 0;
    if(i==j) //smallest valid i/p
    {
        if(output == true)
        {
            if(s[i] == 'T') // i& j index pointer always lies either on T or F
                return dp[i][j][output] = 1;
            else
                return dp[i][j][output] = 0;
        }
        else if(output == false)
        {
            if(s[i] == 'F')
                return dp[i][j][output] = 1;
            else
                return dp[i][j][output] = 0;
        }
    }              ////Base Condition



    int ans = 0;
    for(int k=i+1; k<=j-1; k+=2) // k breaking subproblems index pointer always lies either on char | or & or ^
    {
        int lt,rf,lf,rt;
        if(dp[i][k-1][true] != -1)
        {
            lt = dp[i][k-1][true];
        }
        else
        {
            lt = TBP(s, i ,k-1 , true);
            dp[i][k-1][true] = lt;
        }

        if(dp[k+1][j][false] != -1)
        {
            rf = dp[k+1][j][false];
        }
        else
        {
            rf = TBP(s, k+1 ,j , false);
            dp[k+1][j][false] = rf;
        }

        if(dp[i][k-1][false] != -1)
        {
            lf =  dp[i][k-1][false];
        }
        else
        {
            lf = TBP(s, i ,k-1 , false);
            dp[i][k-1][false] = lf;
        }

        if(dp[k+1][j][true] != -1)
        {
            rt = dp[k+1][j][true];
        }
        else
        {
            rt = TBP(s, k+1 ,j , true);
            dp[k+1][j][true] = rt;
        }


        //finding ans according to the operator, s[k], at breaking index pointer at k
        if(s[k] == '&')
        {
            if(output == true)
                ans += lt*rt;
            else if(output == false)
                ans += lt*rf + lf*rt + lf*rf;
        }
        else if(s[k] == '|')
        {
            if(output == true)
                ans += lt*rt + lt*rf + lf*rt;
            else if(output == false)
                ans += lf*rf;
        }
        else if(s[k] == '^')
        {
            if(output == true)
                ans += lt*rf + lf*rt;
            else if(output == false)
                ans += lt*rt + lf*rf;
        }
    }
    return dp[i][j][output] = ans%1003;
}

int main()
{
    int t;
    cin>>t;
    while(t--)
    {
        memset(dp, -1, sizeof(dp));
        int n;
        cin>>n; //str length assuming less than 1000
        string str;
        cin>>str;
        int TrueNoOfWaysParenthesize  = TBP(str, 0 ,n-1 , true); //final value of expression to be evaluated  true.
        cout<< TrueNoOfWaysParenthesize <<endl;
    }
}

```