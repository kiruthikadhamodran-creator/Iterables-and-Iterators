 Algorithm: Probability of Selecting 'a'
The algorithm follows a combinatorial approach to determine the likelihood of a specific character appearing in a subset.
Standardize Input:
Read the total count 
.
Sanitize the input string by removing whitespace to create a clean list of characters.
Read the subset size 
.
Define Sample Space:
Calculate the total number of possible ways to choose 
 items from 
 items using the formula:

Generate and Filter:
Systematically generate every unique combination of the input characters with length 
.
For each combination, perform a membership check to see if the character 'a' is present.
Aggregate:
Maintain a running counter (cnt) that increments only when a combination contains at least one 'a'.
Compute Probability:
Divide the "successful" combinations by the "total" combinations.
Format the result to a fixed precision of 3 decimal places.
