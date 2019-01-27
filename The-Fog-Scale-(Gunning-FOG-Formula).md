As per the definition in Wikipedia, "_**the index estimates the years of formal education a person needs to understand the text on the first reading**_. For instance, a fog index of 12 requires the reading level of a United States high school senior (around 18 years old). The test was developed in 1952 by Robert Gunning, an American businessman who had been involved in newspaper and textbook publishing."

## **Grade level = 0.4 * ( (Average Sentence Length) + (Percentage of Complex Words) )**

**Average Sentence Length = No. of Words / No. of Sentences**

**Percentage of Complex Words = (No. of Complex Words / No. of Words) * 100**

**NOTE:** _A word should be categorized as 'complex' if it contains three or more syllables. Proper nouns, familiar jargons, compound words, and common suffixes like -es, -ed, -ing etc., **should not be counted** as complex._

The following would be the steps during development:
* Define a function that counts no. of words in the input text.
* Define a function that counts no. of sentences in the input text.
* Define a function that counts no. of syllables in a specific word in the input text.
* Define a function that calculates the Average Sentence Length, Percentage of Hard (Complex) Words and finally, the Gunning Fog Index.

Based on the inputs/calculations required in the remaining readability scores, we can change the way our functions are defined. What is written above is specific to the calculation of Gunning Fog Index.