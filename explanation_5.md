<!--
Problem 5: Autocomplete with Tries

Provide an explanation for your answer, clearly organizing your thoughts into
concise and easy-to-understand language.

Focus on explaining the reasoning behind your decisions rather than giving a 
detailed description of the code. For instance, why did you choose a particular 
data structure? Additionally, discuss the efficiency of your solution in terms 
of time and space complexity. If necessary, you can support your explanation 
with code snippets or mathematical formulas. For guidance on how to write 
formulas in markdown, refer to https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/writing-mathematical-expressions.
-->

For this problem i relied on creating nodes with 26 characters representing a-z. For the insert method I converted each character into an index based on the letter. I also created a child node if not already created. For the suffix method I relied on a recursive approach to loop through each of the children which represent each letter and I built the string if the node represented the end of the word. This was similar for the prefix as well as I search the last node for the given prefix and return the character based ont he avaliable options.The time complexity of the algorithm is dependent on the length of the word due to the recursive function used so O(w) where w is the number of characters and the space complexity is O(n) as the size of the data structure increases linearly.