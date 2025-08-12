<!--
Problem 2: Search in a Rotated Sorted Array

Provide an explanation for your answer, clearly organizing your thoughts into 
concise and easy-to-understand language.

Focus on explaining the reasoning behind your decisions rather than giving a 
detailed description of the code. For instance, why did you choose a particular 
data structure? Additionally, discuss the efficiency of your solution in terms 
of time and space complexity. If necessary, you can support your explanation 
with code snippets or mathematical formulas. For guidance on how to write 
formulas in markdown, refer to https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/writing-mathematical-expressions.
-->

This algorithm is similar to binary search and is based off binary search as it relies on the fact that one half (left or right) is sorted in a rotated array so it checks both sides and itterates till the number in found within that half. The time complexity is O(log(n)) just like binary search as each itteration reduces the time by half. The space complexity is 0(n) as no new data structures are created apart from the given array.