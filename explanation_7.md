<!--
Problem 7: Request Routing in a Web Server with a Trie

Provide an explanation for your answer, clearly organizing your thoughts into 
concise and easy-to-understand language.

Focus on explaining the reasoning behind your decisions rather than giving a 
detailed description of the code. For instance, why did you choose a particular 
data structure? Additionally, discuss the efficiency of your solution in terms 
of time and space complexity. If necessary, you can support your explanation 
with code snippets or mathematical formulas. For guidance on how to write 
formulas in markdown, refer to https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/writing-mathematical-expressions.
-->

I started off this problem by basing my solution off problem number 5 as I reused the same RouteTrie structure. For the lookup and splitpath methods I tried relied on using the find method from RouteTrue to get the root handler. For the split path I used python's split and join methods to re format the paths. Overall the time complexity of this algorithm was O(n) where n is the number of segments for a set path and the space complexiy is O(n) as well as the size of the data structure increases linearly based on the input size.