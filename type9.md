# Count the number of subset with given difference :-

# Given an array Arr[] and a difference diff, find the number of subsets that array can be divided so that each the difference between the two subset is the given diff.

Example:

Input: Arr[] : 1,1,2,3
diff: 1

Output: 3

```cpp

// let's say s1 is a subset and s2 is another subset

// sum(s1) + sum(s2) = sum where sum is sum of array elements

// Given, sum(s1) - sum(s2) = diff

// So, sum(s1) = (diff + sum)/2;

// So, the answer is findings subsets whose sum is (diff + sum)/2;

```