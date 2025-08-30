# Minimum number of insertions to make a string palindrome :-

# Given a string, find the minimum number of characters to be inserted to form Palindrome string out of given string

Examples:
ab: Number of insertions required is 1. bab
aa: Number of insertions required is 0. aa

```cpp

Answer is str.length - LPS(longest palindromic subsequence)

```