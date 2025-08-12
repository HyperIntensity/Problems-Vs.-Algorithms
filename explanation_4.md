<!--
Problem 4: Dutch National Flag Problem

Provide an explanation for your answer, clearly organizing your thoughts into
concise and easy-to-understand language.

Focus on explaining the reasoning behind your decisions rather than giving a 
detailed description of the code. For instance, why did you choose a particular 
data structure? Additionally, discuss the efficiency of your solution in terms 
of time and space complexity. If necessary, you can support your explanation 
with code snippets or mathematical formulas. For guidance on how to write 
formulas in markdown, refer to https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/writing-mathematical-expressions.
-->

For this problem I used a while loop traversal where I checked for 3 main conditions. The first was when the current element's value was 0 where I move the low and current forward as this would mean swapping zero forward. The second case was when the current element's value was 1 which would mean its already in the middle so no swap was needed. Finally the third condition was if the current element's value was 2 where it would be swapped with the last to move it back to the end. This algorithm has a time complexity of O(n) - Linear as only a single traversal was used and a space complexity of O(n) as no new data structures were created.