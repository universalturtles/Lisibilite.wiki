# What is readability?
> https://en.wikipedia.org/wiki/Readability


# Terms Dict

|Abbr| Full Form|Applicable Algo #|
| ---- |-----|-----|
|FRES |Flesch Reading Ease Score|1|
|TW|Total Words|1,2|
|TSe|Total Sentences|1,2|
|TSy|Total Syllables|1,2|
|FKGL|Flesch-Kincaid Grade Level|2|



# Flesch–Kincaid readability tests
> https://en.wikipedia.org/wiki/Flesch–Kincaid_readability_tests
## The Flesch Reading Ease formula (Alg# 1)
**Extensive Reading and Discussion from the original source**
> https://web.archive.org/web/20160712094308/http://www.mang.canterbury.ac.nz/writing_guide/writing/flesch.shtml
### Important Learnings
* Used for identifying documents that are easier to read.
* Higher the score - easier to read.
* Lower the score - hard to read.
* The highest (easiest) readability score possible is 121.22 (If all sentences consists of only one syllable words - literally impossible).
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

The output value when greater than 10, it means the number of years of education required to read the text. Ideally, 10 is Grade 4 for a native tongue child.

# The Fog Scale (Gunning FOG Formula)
> https://en.wikipedia.org/wiki/Gunning_fog_index

# The SMOG Index.
> https://en.wikipedia.org/wiki/SMOG

# The Coleman-Liau Index.
> https://en.wikipedia.org/wiki/Coleman–Liau_index

# Automated Readability Index. 
> https://en.wikipedia.org/wiki/Automated_readability_index

# Linsear Write Formula.
> https://en.wikipedia.org/wiki/Linsear_Write