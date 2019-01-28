# What is readability?
> https://en.wikipedia.org/wiki/Readability


# Terms Dict

|Abbr| Full Form|Applicable Algo #|Comments / Notes|
| ---- |-----|-----|----|
|FRES |Flesch Reading Ease Score|1||
|FKGL|Flesch-Kincaid Grade Level|2||
|GFI|Gunning Fog Index|3||
|ARI|Automated Readability Index|4||
|SMOG|Simple Measure of Gobbledygook|5||
|CLI|Coleman-Liau Index|6||
|LWS|Linsear Write Score|7||
|FRY|Fry Readability Formula|8||
|IS|Intermediate Score (LWS)|7||
|TW|Total Words|1,2,3,4,6,7||
|TSe|Total Sentences|1,2,3,4,5,6,7||
|TSy|Total Syllables|1,2,3|All numeric words are said to one syllable|
|TCW|Total Complex Words|3,5,7|Words having three or more syllables. Also called as _polysyllables_|
|TEW|Total Easy Words|7|Words having 2 or less syllables|
|TCh|Total Characters|4,6|Both letters and numbers|

# Flesch–Kincaid readability tests
> https://en.wikipedia.org/wiki/Flesch–Kincaid_readability_tests
## The Flesch Reading Ease formula (Alg# 1)
**Extensive Reading and Discussion from the original source**
> https://web.archive.org/web/20160712094308/http://www.mang.canterbury.ac.nz/writing_guide/writing/flesch.shtml
>https://scholarworks.wmich.edu/cgi/viewcontent.cgi?referer=https://en.wikipedia.org/&httpsredir=1&article=1792&context=reading_horizons
### Important Learnings
* Used for identifying documents that are easier to read.
* Higher the score - easier to read.
* Lower the score - hard to read.
* The highest (easiest) readability score possible is 121.22 (If all sentences consist of only one syllable words - literally impossible).
* Used by US Department of Defence to calculate grade their docs.
* Used in many words processors, including Grammarly.

### Score Calculation
`FRES = 206.835 - (1.015 * TW / TSe) - (84.6 * TSy / TW)`

### Score Interpretation

|Score	|School level |	Notes|
| ------------- |-------------| -----|
|100.00-90.00	| 5th grade	|Very easy to read. Easily understood by an average 11-year-old student.|
|90.0–80.0	|6th grade|	Easy to read. Conversational English for consumers.|
|80.0–70.0	|7th grade|	Fairly easy to read.
|70.0–60.0	|8th & 9th grade|	Plain English. Easily understood by 13- to 15-year-old students.|
|60.0–50.0|	10th to 12th grade	|Fairly difficult to read.|
|50.0–30.0|	College	Difficult to read.||
|30.0–0.0|	College graduate|	Very difficult to read. Best understood by university graduates.|

## The Flesch-Kincaid Grade Level (Alg# 2)
**Extensive Reading from the Source Article**
> https://apps.dtic.mil/dtic/tr/fulltext/u2/a006655.pdf

### Important Learnings
* Extensively used in Education.
* Unlike FRES, provides a US School grade level instead of score.
* Means the number of years of education generally required to understand this text
* **Relevant when the formula results in a number greater than 10.**
* Does not have an upper bound value and hence can sometimes give unacceptable results.
* The lowest grade level score, in theory, is −3.40.

### Score Calculation
`FKGL = (0.39 * TW / TSe) + (11.8 * TSy / TW) - 15.59`

### Score Interpretation
The output value when greater than 10, it means the number of years of education required to read the text. Ideally, 10 is Grade 4 for a native tongue child.

# The Fog Scale (Gunning FOG Formula)
> https://en.wikipedia.org/wiki/Gunning_fog_index

**Extensive Reading from the Source Article**
> http://www.readabilityformulas.com/gunning-fog-readability-formula.php

## The Gunning Fog Index (Alg# 3)
### Important Learnings
* Estimates the years of formal education a person needs to understand the text on the first reading.
* Commonly used to confirm that text can be read easily by the intended audience.
* A word should be categorized as 'complex' if it contains three or more syllables. Proper nouns, familiar jargons, compound words, and common suffixes like -es, -ed, -ing etc., should not be counted as complex.
* Texts for a wide audience generally need a fog index less than 12. 
* Texts requiring near-universal understanding generally need an index less than 8.
* Limitation - While the fog index is a good sign of hard-to-read text, it has limits. Not all complex words are difficult. For example, "interesting" is not generally thought to be a difficult word, although it has four syllables. A short word can be difficult if it is not used very often by most people. The frequency with which words are in normal use affects the readability of text.

### Score Calculation
`GFI = 0.4 * [ (TW / TSe) + 100 * (TCW / TW) ]`

### Score Interpretation
|Fog Index | Reading Level by Grade |
|--------- |------------------------|
|17|  College Graduate
|16|  College Senior
|15|  College Junior
|14|  College Sophomore
|13|  College Freshman
|12|  High School Senior
|11|  High School Junior
|10|  High School Sophomore
|9 |  High School Freshman
|8 |  Eighth Grade
|7 |  Seventh Grade
|6 |  Sixth Grade

# Automated Readability Index (Alg# 4)
> https://en.wikipedia.org/wiki/Automated_readability_index

**Extensive Reading from the Source Article**
> https://apps.dtic.mil/dtic/tr/fulltext/u2/667273.pdf

### Important Learnings
* Used to gauge the understandability of the text
* Produces the approximate US Grade level required to study the text
* Nondiscrete scores are always **rounded**
* ARI, along with the Coleman–Liau, is the only two that relies on a factor of characters per word.
* More suited for computerized calculation since it relies on TCh, TW, and TS rather than TSy as a factor (ref Terms Dict).

### Score Calculation
`ARI = (4.71 * TCh * TW) + (0.5 * TW * TSe) - 41.43`

### Score Interpretation
| Score	|Age	|Grade Level|
| ----- | ----- | ------- |
|1	|5-6|	Kindergarten|
|2	|6-7|	First/Second Grade|
|3	|7-9|	Third Grade|
|4	|9-10|	Fourth Grade|
|5	|10-11|	Fifth Grade|
|6	|11-12|	Sixth Grade|
|7	|12-13|	Seventh Grade|
|8	|13-14|	Eighth Grade|
|9	|14-15|	Ninth Grade|
|10|	15-16|	Tenth Grade|
|11|	16-17|	Eleventh Grade|
|12|	17-18|	Twelfth grade|
|13|	18-24|	College student|
|14|	24+	|Professor|

# The SMOG Index (Alg# 5)
> https://en.wikipedia.org/wiki/SMOG

**Extensive Reading from the Source Article**
> https://ogg.osu.edu/media/documents/health_lit/WRRSMOG_Readability_Formula_G._Harry_McLaughlin__1969_.pdf
> https://library.med.utah.edu/Patient_Ed/workshop/handouts/smog_formula.pdf
>https://scholarworks.wmich.edu/cgi/viewcontent.cgi?referer=https://en.wikipedia.org/&httpsredir=1&article=1792&context=reading_horizons
### Important Learnings
* SMOG is an acronym for **Simple Measure of Gobbledygook**, developed by G. Harry McLaughlin in 1969.
* Regarded as a more accurate and more easily calculated substitute for the Gunning Fog Index.
* A measure of readability that estimates the years of education needed to understand a piece of writing. 
* SMOG is widely used for checking health messages.
* A 2010 study published in the Journal of the Royal College of Physicians of Edinburgh stated that “SMOG should be the preferred measure of readability when evaluating consumer-oriented healthcare material.”
* The study also found that “The Flesch-Kincaid formula significantly underestimated reading difficulty compared with the gold standard SMOG formula.”
* The SMOG grade yields a 0.985 correlation with a standard error of 1.5159 grades with the grades of readers who had 100% comprehension of test materials.
* Applying SMOG to other languages lacks statistical validity.
* To make calculating a text's readability as simple as possible an approximate formula was also given — count the words of three or more syllables in three 10-sentence samples, estimate the count's square root (from the nearest perfect square), and add 3.

### Score Calculation
`SMOG = [ 1.0430 *  √ ( TCW * ( 30 / TSe ) ) ] + 3.1291`

### Score Interpretation
|Total Polysyllabic Word Count | Approximate Grade Level (+1.5 Grades)|
|------------------------------|--------------------------------------|
|1 - 6    | 5 |
|7 - 12   | 6 |
|13 - 20  | 7 |
|21 - 30  | 8 |
|31 - 42  | 9 |
|43 - 56  | 10|
|57 - 72  | 11|
|73 - 90  | 12|
|91 - 110 | 13|
|111 - 132| 14|
|133 - 156| 15|
|157 - 182| 16|
|183 - 210| 17|
|211 - 240| 18|

# The Coleman-Liau Index (Alg# 6)
> https://en.wikipedia.org/wiki/Coleman–Liau_index

**Extensive Reading from the Source Article**
> https://psycnet.apa.org/record/1975-22007-001 (Paid Article)

### Important Learnings
* To gauge the **understandability** of the text
* Output's approximate US Grade required to read the text
* Uses TCh like ARI and unlike other Algos.
* Well suited for Computerized scoring since it uses TCh over TSy.


### Score Calculation
`CLI = (0.0588 * ACh) - (0.296 * ASe) - 15.8`

`ACh = TCh / TW * 100`

`ASe = TSe / TW * 100`

**Simplified Formula**

`CLI = [0.0588 * (TCh / TW * 100)] - [0.296 * (TSe / TW * 100)] - 15.8`

### Score Interpretation
Can make use of the interpretation of ARI
> https://github.com/ats0stv/Lisibilite/wiki/The-First-Set-of-Readability-Indices-with-their-wikipedia-links#score-interpretation-3

# Linsear Write Formula (Alg# 7)
> https://en.wikipedia.org/wiki/Linsear_Write

**Extensive Reading from the Source Article**
> https://web.archive.org/web/20080111064508/http://www.arkbar.com/Ark_Lawyer_Mag/Articles/JURYFall02.html
> https://web.archive.org/web/20080324025004/http://oleandersolutions.com/linsearwrite.html

### Important Learnings
* Developed by Rudolf Flesch in 1940s for the US Air Force
* Primarily used by the US Air Force to gauge technical docs
* Also used to gauge whether Jury instructions are readable by the public
* Packages available in koRpus R library and textstat Python library

### Score Calculation

`IS = {[1 * (TEW / TW * 100)] + [3 * (TCW / TW * 100)]} / (TSe / TW * 100)`

```
if IS > 20:
	LWS = IS / 2
else:
	LWS = (IS - 2) / 2
```
### Score Interpretation
> Need to decide. No clear information available.


# Fry Readability Formula (Alg# 8)
> https://en.wikipedia.org/wiki/Fry_readability_formula

**Extensive Reading from the Source Article**
> https://scholarworks.wmich.edu/cgi/viewcontent.cgi?referer=https://en.wikipedia.org/&httpsredir=1&article=1792&context=reading_horizons
> http://www.readabilityformulas.com/fry-graph-readability-formula.php
> http://www.readabilityformulas.com/free-fry-graph-test.php
### Important Learnings
* Developed by Edward Fry in 1968, also known as Fry Readability Graph
* Represented using a graph of the average number of sentences (y-axis) v/s syllables per 100 words (x-axis)
* Used for regulatory purpose such as healthcare, to ensure publications have have a level of readability accessible by a larger population

### Score Calculation
```
Step 1: Select 3 samples of 100-word passages randomly (eliminate the numbers from word count), in the beginning, middle and end, using no proper nouns.
Step 2: Count the number of sentences in all three 100-word passages, estimating the fraction of the last sentence to the nearest 1/10th. 
Step 3: Count the number of syllables in all three 100-word passages. Make a table as follows:
```
|                    |Number of Sentences | Number of syllables|
|--------------------|--------------------|--------------------|
|First 100 words|||
|Second 100 words|||
|Third 100 words|||
|Total|||
|Average|||
```
Step 4: Enter the graph with Average Sentence Length and Average Number of Syllables. Plot dot where the two lines intersect. Area where dot is plotted signifies the approximate reading grade level of the content. 
```
![](https://upload.wikimedia.org/wikipedia/commons/thumb/4/47/Fry_Graph.png/400px-Fry_Graph.png) 
```
Step 5: If there is a great deal of variability, more sample counts can be put into the average. 
```
### Score Interpretation
Scores that appear in the dark area (long sentences and long words) are invalid.

The graph will output a number from 1 to 15 and visually plot its coordinates on a graph between two parallel lines. The number between the two parallel lines represents the U.S. grade level. For example, a score of 8 indicates that the text is understood by an average student in 8th grade.