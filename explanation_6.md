<!--
Problem 6: Unsorted Integer Array

Provide an explanation for your answer, clearly organizing your thoughts into
concise and easy-to-understand language.

Focus on explaining the reasoning behind your decisions rather than giving a 
detailed description of the code. For instance, why did you choose a particular 
data structure? Additionally, discuss the efficiency of your solution in terms 
of time and space complexity. If necessary, you can support your explanation 
with code snippets or mathematical formulas. For guidance on how to write 
formulas in markdown, refer to https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/writing-mathematical-expressions.
-->

For this problem I started off by accouting for an empty list then assumed both my min and max were the first element. After I looped through the list and if the current number was bigger than the max the amx would be updated to the current value. The same for the min as well and finally I returned the result. Since there was a singular for loop with n number of elements the time complexity is O(n) and space complexity of O(n) as no new data structures were created.