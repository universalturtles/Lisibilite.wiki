This is the first attempt to develop an algorithm that does effective parsing of the input text and calculates the readability scores, using all identified methods.

> ## **Key Objective: The input text must be parsed only once.**

## Potential Steps:

**[1] Read the input text & store it.**

**[2] Apply Sentence Tokenization to the whole input text.**
* Returns a list of sentences.
* Capture the length of the list - Value of the parameter **TSe**
		
**[3] Iterate over the obtained list of sentences, pick each sentence and apply Word Tokenization to it.**
* Check if the token is a stopword or a punctuation. If not, append to the list of words.
* Returns the list of tokens.
* Capture the length of the list - Value of the parameter **TW**
		
**[3] Iterate over the list of tokens, pick each token & count the no. of syllables in it.**
* If there are 3 or more syllables in a word, append it to the list of Complex Words. Else, append it to the list of Easy Words.
    * Length of the list of complex words gives us the parameter **TCW** & the length of the list of easy words gives us the parameter **TEW**.
* Every time a syllable is found, keep incrementing a counter which to get the value of the parameter **TSy**.
* For every alphanumeric character in the token, keep incrementing a counter to get the value of the parameter **TCh**.
				
**[4] Calculate the readability scores using each of the identified methods.**
* Calculate the values of **ES, FKGL, GFI, ARI, SMOG, CLI, LWS, IS & FRY**, using the corresponding formulae.
* Based on the score, display the score-interpretation.