Regular Expression Modifiers
Modifiers can be used to perform case-insensitive more global searches:

**Modifier	Description	**
1. i	Perform case-insensitive matching	
1. g	Perform a global match (find all matches rather than stopping after the first match)	
1. m	Perform multiline matching
Brackets are used to find a range of characters:

**Expression	Description	**
1. [abc]	Find any of the characters between the brackets	
1. [0-9]	Find any of the digits between the brackets	
1. (x|y)	Find any of the alternatives separated with |

**Quantifier	Description	**
1. n+	Matches any string that contains **at least one** n
1. n*	Matches any string that contains **zero or more **occurrences of n
1. n?	Matches any string that contains **zero or one **occurrences of n