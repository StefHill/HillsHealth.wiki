## Analysing Data

#### Exploring and interpreting data
Dataset terminology; 
* Observations (or cases, or sampling units) refer to objects (people, countries, . . . ) on which characteristics are recorded. 
* Variables are the characteristics recorded, and the pattern of variation of a variable is its distribution. 
* Variables are linked if they are each recorded for the same observations. 
* A variable is **continuous** if its values are numerical and all values in an interval are possible. 
* A variable is **discrete** if its values are numerical but only particular values (typically, integers) are possible. 
* A variable is **categorical** if its values indicate to which group an observation belongs. 
* A categorical variable is **ordinal** if its values correspond to labels which have a natural ordering (agree, mildly agree, mildly disagree, disagree). 
* A categorical variable is **nominal** if its values correspond to labels but the labels do not have a natural ordering (woodland, swamp, desert).

## Numerical Summaries

|<img width=75/>|Sample Quartiles <img width=725/>|
|---|---|
|Detail|![image](https://user-images.githubusercontent.com/45914355/136715553-8367cb69-e8bd-4d71-8cd8-d68f60ba556f.png)|
|Example|...|
|Python|def quantile(x, p): <br>"""returns the pth-percentile value in x"""  <br>p_index = int(p * len(x)) <br>print(sorted(x)[p_index]) <br><br>#quantile(ActCost, 0.10)<br>#quantile(ActCost, 0.25)<br>#quantile(ActCost, 0.75)<br>#quantile(ActCost, 0.90)<br>|