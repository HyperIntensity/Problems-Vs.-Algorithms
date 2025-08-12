<!--
Problem 1: Square Root of an Integer

Provide an explanation for your answer, clearly organizing your thoughts into 
concise and easy-to-understand language.

Focus on explaining the reasoning behind your decisions rather than giving a 
detailed description of the code. For instance, why did you choose a particular 
data structure? Additionally, discuss the efficiency of your solution in terms 
of time and space complexity. If necessary, you can support your explanation 
with code snippets or mathematical formulas. For guidance on how to write 
formulas in markdown, refer to https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/writing-mathematical-expressions.
-->

This solution is based on a Newtwon's Method were the final guess is improved based on the following formula: [Guess + (number/guess) / 2] where the final guess improves as the number of iterations go. The time complexity is 0(log n) as the error halves each itteration. The space complexity is 0(n) as the algorithm dosent create any new data structures.