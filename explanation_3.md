<!--
Problem 3: Rearrange Array Digits

Provide an explanation for your answer, clearly organizing your thoughts into
concise and easy-to-understand language.

Focus on explaining the reasoning behind your decisions rather than giving a 
detailed description of the code. For instance, why did you choose a particular 
data structure? Additionally, discuss the efficiency of your solution in terms 
of time and space complexity. If necessary, you can support your explanation 
with code snippets or mathematical formulas. For guidance on how to write 
formulas in markdown, refer to https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/writing-mathematical-expressions.
-->

I relied on merge sort to tackle this problem. First I sorted the array in decending order then I divided the array into two baskets. If the element is odd it was placed into list2 and if even placed into list1. This would build two seperate lists of both large digits that I can add to find the number with the highest sum. The time complexity is O n(log(n)) as merge sort was used and space complexity of O(n) as that is the complexity for merge sort.