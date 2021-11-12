## Exploring and interpreting data
Dataset terminology; 
* Observations (or cases, or sampling units) refer to objects (people, countries, . . . ) on which characteristics are recorded. 
* Variables are the characteristics recorded, and the pattern of variation of a variable is its distribution. 
* Variables are linked if they are each recorded for the same observations. 
* A variable is **continuous** if its values are numerical and all values in an interval are possible. 
* A variable is **discrete** if its values are numerical but only particular values (typically, integers) are possible. 
* A variable is **categorical** if its values indicate to which group an observation belongs. 
* A categorical variable is **ordinal** if its values correspond to labels which have a natural ordering (agree, mildly agree, mildly disagree, disagree). 
* A categorical variable is **nominal** if its values correspond to labels but the labels do not have a natural ordering (woodland, swamp, desert).

|<img width=75/>|Sample Mean <img width=725/>|
|---|---|
|Detail|![image](https://user-images.githubusercontent.com/45914355/136800610-de200f9b-44c5-452b-8f84-02b8cc959b4e.png)|
|Example|![image](https://user-images.githubusercontent.com/45914355/136800886-e26b382f-2eba-4640-93d2-36d14ed19cd3.png)|
|Code/Other|def mean(x): <br>     """average cost""" <br>     print(sum(x) / len(x)) <br><br> #mean(ActCost)|

|<img width=75/>|Sample Quartiles <img width=725/>|
|---|---|
|Detail|![image](https://user-images.githubusercontent.com/45914355/136715553-8367cb69-e8bd-4d71-8cd8-d68f60ba556f.png)|
|Example|In ordered form, quantity prescribed per month over 11 months - 66 72 79 84 102 110 123 144 162 169 414. <br> - quartile <br>![image](https://user-images.githubusercontent.com/45914355/136769389-639ee3a5-132e-4397-b5bf-b64255e87d1b.png) <br> - quartile (if uneven and therefore find quartile between xn and xn+1) ![image](https://user-images.githubusercontent.com/45914355/136769630-e1193521-a276-43d3-a118-31e8913c3962.png)|
|Code/Other|def quantile(x, p): <br>"""returns the pth-percentile value in x"""  <br>p_index = int(p * len(x)) <br>print(sorted(x)[p_index]) <br><br>#quantile(ActCost, 0.10)<br>#quantile(ActCost, 0.25)<br>#quantile(ActCost, 0.75)<br>#quantile(ActCost, 0.90)<br>|

|<img width=75/>|Sample interquartile range <img width=725/>|
|---|---|
|Detail|![image](https://user-images.githubusercontent.com/45914355/136805465-34c0aed8-4a2c-46fe-8eb6-6c3bda26e196.png)|
|Example|...|
|Code/Other|<br>|

|<img width=75/>|Sample Standard Deviation <img width=725/>|
|---|---|
|Detail|![image](https://user-images.githubusercontent.com/45914355/136806037-5e7fb3ba-5b5b-44fe-8c18-c5f09879912c.png)|
|Example|Mean of n=6 scores is 20.3.<br> ![image](https://user-images.githubusercontent.com/45914355/136808687-8bd992f3-448d-4c62-89ce-167fbfb0c632.png) <br> Note that the variance is 8.732. <br> sample interquartile range is usually quoted when the sample median is a good choice of measure of location (it is a resistant measure so if values are removed the IQR does not change much.  Also used for picking out values are certain way along the list of ordered values.  Std dev is not a resistant measure so changes drastically if values removed from calc. The sample standard deviation is usually quoted when the sample mean|
|Code/Other|def standard_deviation(x):<br>"""standard deviation"""<br>return math.sqrt(variance(x))<br><br>#standard_deviation(ActCost)|

|<img width=75/>|Comparative Charts <img width=725/>|
|---|---|
|Detail|To compare data from two groups, particularly when the sample sizes are very different.  Done by scaling all values/frequencies out of 1. <br>Barcharts for - categorical and discrete data.  Hist & boxplots for - continuous variable<br> |
|Example|Frequency hist for females and males (note more females involved) - <br> ![image](https://user-images.githubusercontent.com/45914355/136818750-fa41dcae-db9c-48c1-abd2-a1c4689d1416.png) <br> And same for unit area hist (y-axis < 1)- <br> ![image](https://user-images.githubusercontent.com/45914355/136818834-f682a0fe-8232-4d25-a0d2-f7c952174fda.png)<br> Can also compare 2 or more datasets using comparative box plots (Data for unpleasant memories is more spread out (whiskers). Unpleasant memories bar is right skew, pleasant is not symmetric, but not enough to indicate a skew) - <br>![image](https://user-images.githubusercontent.com/45914355/136818941-b1f039d5-fe84-4bac-8d95-30b3648a5e2c.png)|
|Code/Other|<br>|

## Modelling Variation

![image](https://user-images.githubusercontent.com/45914355/137209714-3e07d681-c8bf-450f-825e-97b834f9e983.png)

|<img width=75/>|Probability Mass Function (pmf) FOR DISCRETE <br> (probability of rolling a 6) <img width=725/>|
|---|---|
|Detail|![image](https://user-images.githubusercontent.com/45914355/136955094-3737df8e-7da8-4bae-b24c-aaee5fa9a1cc.png)|
|Example|Probability of each individual outcome of a variable (P of all individual outcomes = 1 and all outcomes 0 < p(x) <= 1 <br> ![image](https://user-images.githubusercontent.com/45914355/136955774-428b67aa-be7b-48df-9a77-6138ec895061.png) <br> pmf is as below... <br> ![image](https://user-images.githubusercontent.com/45914355/136955664-874a238a-8fa4-4898-aa5c-9b495ef46724.png)|
|Code/Other|<br>|

|<img width=75/>|Probability Density Function (pdf) FOR CONTINUOUS.  Indefinite integrals <img width=725/>|
|---|---|
|Detail|Calculate the shaded area. *f* is the standard notation for a p.d.f. These are indefinite integrals as we won't specify a range of values for x to integrate <br> ![image](https://user-images.githubusercontent.com/45914355/136959778-dc0edb5d-fbc3-44d1-98a5-832c3a0c73eb.png)|
|Example|Integrate constants and powers in the polynomial <br> ![image](https://user-images.githubusercontent.com/45914355/136966382-7a9a3777-b605-44f2-ab46-8537d047f09f.png) <br> ![image](https://user-images.githubusercontent.com/45914355/136966513-706c9366-7aba-45ed-862a-b370f463b1d1.png) <br> ![image](https://user-images.githubusercontent.com/45914355/136966686-f37d67a8-6b04-4d33-8f84-d544ac7f108a.png) <br> Combine constants and powers in the polynomial <br> ![image](https://user-images.githubusercontent.com/45914355/136968568-d0f97724-d602-4aa3-bb4b-bd8547dccfb0.png) <br> ![image](https://user-images.githubusercontent.com/45914355/136968670-b8582144-f1fb-418c-a6bd-be770d43ec2e.png) <br> ![image](https://user-images.githubusercontent.com/45914355/136972078-e88a017c-ff10-4ef1-84f5-d2f8bcf26648.png)|
|Code/Other|<br>|

|<img width=75/>|Probability Density Function (pdf) FOR CONTINUOUS.  Definite integrals <br> (probability of being 170.5cm to 184.5 cm tall) <img width=725/>|
|---|---|
|Detail|![image](https://user-images.githubusercontent.com/45914355/136971406-00feeda1-1b98-47c8-a641-44ae00871922.png) <br> which can be calculated as follows...<br> ![image](https://user-images.githubusercontent.com/45914355/136971634-c50dafaa-f86f-4499-9a86-946f78a2f4a0.png)|
|Example|EVALUATE INTEGRALS... <br>![image](https://user-images.githubusercontent.com/45914355/136971834-25e8c51b-58ab-4eba-8c71-9d53eaad307b.png) <br> ![image](https://user-images.githubusercontent.com/45914355/136974209-adaae539-8774-4bae-81d1-a18eb4450d4d.png) <br> ![image](https://user-images.githubusercontent.com/45914355/137035001-d3d7fac1-432c-4fd1-b494-aef33ced4057.png) <br> ![image](https://user-images.githubusercontent.com/45914355/137035115-a73b4682-58f5-4037-8695-8982433ea79d.png) <br><br> Practice with Probabilities... <br> ![image](https://user-images.githubusercontent.com/45914355/136979024-162d3f42-9848-4d61-8af1-b23004bc19c6.png) <br><br> ![image](https://user-images.githubusercontent.com/45914355/136979729-1ed2c27c-8109-47d5-af2c-bc3afcf98107.png) <br><br>![image](https://user-images.githubusercontent.com/45914355/137035249-535909f5-00f0-4836-a86f-3a6ea515c283.png)|
|Code/Other|<br>|

|<img width=75/>|Check validity of a pdf <img width=725/>|
|---|---|
|Detail|Range must be non-negative and must integrate to 1|
|Example|The range is positive between 20 and 30 as shown below...<br> ![image](https://user-images.githubusercontent.com/45914355/137032138-22d8c8e3-4cf6-4503-ae66-5fb4f67d759c.png) <br> ![image](https://user-images.githubusercontent.com/45914355/137032195-ab9593ca-81c2-4cbc-9a73-8a8d6863c356.png) <br> And the integral does integrate to 1 over it's range as shown below <br> ![image](https://user-images.githubusercontent.com/45914355/137032390-eb9e9b2e-437d-42a9-9639-df97cdd98eb0.png)|
|Code/Other|..<br>|

|<img width=75/>|Cumulative Distribution Function (Discrete Case) <br> (probability of rolling less than 2) <img width=725/>|
|---|---|
|Detail|![image](https://user-images.githubusercontent.com/45914355/137036088-357e304c-4c94-4f39-a2ba-f436837abc0e.png)|
|Example| For an unbiased die, the probability mass function of Y , the score that appears when it is rolled, is given by p(y) = 1/6, y= 1,2,3,4,5,6. The cumulative distribution function is defined by F(y) = P(Y ≤ y).  So F(3) = P(Y ≤ 3) = P(Y = 1 or 2 or 3) = =p(1) + p(2) + p(3) = 3/6 = 1/2 <br><br> ![image](https://user-images.githubusercontent.com/45914355/137036938-123bdff3-82fe-49a3-9e44-3dc790c02f72.png) <br><br> Probability that the score obtained when the die is rolled is at most 2 is P(Y ≤ 2) = F(2) = 1/3.  The probability that the score is less than 5 is P(Y <5) = P(Y ≤ 4) = F(4) = 2/3. The probability that the score is greater than 4 is P(Y >4) = 1−P(Y ≤ 4) = 1−F(4) = 1− 2/3 = 1/3 |
|Code/Other|..<br>|

|<img width=75/>|Cumulative Distribution Function (Continuous Case) <br> (probability of being under 184.5cm tall) <img width=725/>|
|---|---|
|Detail|![image](https://user-images.githubusercontent.com/45914355/137037348-e770a41f-ceda-4d7e-a1ab-b76c19706e57.png)|
|Example|POWER CDF <br> random variable X with range (0,1) <br> ![image](https://user-images.githubusercontent.com/45914355/137037884-7b83d764-6415-466e-9e63-e23078d6c0c2.png) <br> ![image](https://user-images.githubusercontent.com/45914355/137039141-b4823c75-69fc-41df-83d9-9fd6a0348979.png) <br><br> ![image](https://user-images.githubusercontent.com/45914355/137039179-e5268bd4-ab12-4e89-81a4-bfbe33b9818d.png) <br><br> POLYNOMIAL CDF <br> random variable X with range (1,2) <br> ![image](https://user-images.githubusercontent.com/45914355/137038048-22eb0389-89c4-4e7b-a3ae-e36f637f30b3.png) <br><br> ![image](https://user-images.githubusercontent.com/45914355/137039251-a756e657-ae35-4431-8cf5-7cd0ffa9f54b.png) <br> ![image](https://user-images.githubusercontent.com/45914355/137039286-99decfd8-d23c-4838-af6c-1c8b93199f73.png)|
|Code/Other|..<br>|

|<img width=75/>|CDF EXAMPLE <img width=725/>|
|---|---|
|Detail|![image](https://user-images.githubusercontent.com/45914355/137039963-412f7873-3c14-449b-8e33-8840b7d3ea87.png) <br> Calc... a) verify f is a valid pdf, b) show cdf given by <br>![image](https://user-images.githubusercontent.com/45914355/137040154-d14ba973-5310-4872-a76b-6178134cc84b.png) <br> c) What is the probability that the bulldozer’s return time is greater than a minute, d)What is the probability that the bulldozer’s return time is between30 seconds and a minute|
|Example|![image](https://user-images.githubusercontent.com/45914355/137040309-5c511de7-bf06-4817-9f6f-23ebdf03290b.png)|
|Code/Other|..<br>|

## Models for Discrete Data

![image](https://user-images.githubusercontent.com/45914355/137456319-3acdac94-958f-465d-afd1-fa9a5982c300.png)

|<img width=75/>|Bernoulli Distribution <br> (probability of flipping heads) <img width=725/>|
|---|---|
|Detail|![image](https://user-images.githubusercontent.com/45914355/137147901-b87b4e6c-5f18-47b5-b468-05d9933705f1.png)|
|Example|6503 women, 591 of the women were found to have passed menopause <br> If one of these women is chosen at random, calculate the probability that she has passed the menopause <br><br> ![image](https://user-images.githubusercontent.com/45914355/137148432-4c0b09e0-32d9-4500-a531-a9d5ebf5985f.png) <br> Define a variable X to indicate whether a woman randomly chosen from this population has passed the menopause, and write down its probability mass function <br><br> ![image](https://user-images.githubusercontent.com/45914355/137148533-0cc614b8-9315-4bb2-8aa7-b990c63d9ad8.png)|
|Code/Other|..<br>|

|<img width=75/>|Binomial Probability Distribution <br> (probability of flipping 14 heads in 20) <img width=725/>|
|---|---|
|Detail|![image](https://user-images.githubusercontent.com/45914355/137150100-6ce53243-6eb2-4ee4-a8b5-9b6e0b54df08.png) <br><br> or written as.. probability of one outcome over the other, and the result of the trial does not affect the result of another trial.  e.g. flip a coin 100 times with p=0.5 per flip.  The outcome of 1 flip does not affect outcome of any other flip (i.e. independent).  This is therefore a binomial distribution with parameters 100 and p=0.5 (X ~ B(100,0.5) |
|Example|Is a new drug beneficial for a number of patients (i.e. looks at outcome of groups)|
|Code/Other|..<br>|

|<img width=75/>|Binomial Probability Distribution (probability mass function) <br> (probability of flipping 14 heads in 20) <img width=725/>|
|---|---|
|Detail|..|
|Example|TWO OUTCOMES...<br> Consider tossing a coin three times and counting the number of heads. The number of heads could be modelled by a binomial distribution with parameters n = 3 and p = 1/2. The possible numbers of heads arising in three tosses of a coin are 0, 1, 2 or 3. So the range of the B(3, 1/2) distribution is {0, 1, 2, 3}. <br> 1 in 3 people will answer Yes to the question 'are you seeking a job outside london'.  What is probability that 2 out 3 people will answer yes? <br><br> Stage 1; calc probability for 1 one combination...<br> ![image](https://user-images.githubusercontent.com/45914355/137169624-7e1ccb77-e4d6-48b8-927b-2bcf7cd2864e.png) <br> Stage 2; multiply by all different ways of getting 2 out of 3 people answering yes.. <br> ![image](https://user-images.githubusercontent.com/45914355/137169690-d2e46657-41d5-41ae-bf0d-01c1ac236a26.png) <br> Stage 3; add together to get P of 2 yeses and one No..<br> ![image](https://user-images.githubusercontent.com/45914355/137169745-1610e050-c103-4c61-9644-769a091dc1ba.png) <br><br> MULTIPLE OUTCOMES... <br> ![image](https://user-images.githubusercontent.com/45914355/137169896-4a013cde-8097-4c6d-9f28-0a3a9eb8687c.png) <br> or in summary... <br> ![image](https://user-images.githubusercontent.com/45914355/137170032-f88f22a6-849b-4be0-a88d-94ab62677852.png) <br> So what about probability of 7 'Yes' and 3 'No' from 10 people? <br> ![image](https://user-images.githubusercontent.com/45914355/137171935-430f0bd6-014e-440d-b813-490b3e227340.png) ![image](https://user-images.githubusercontent.com/45914355/137172223-ea148939-c388-40d3-801a-7a4d6a434904.png) <br><br> CALCULATING BINOMIAL PROBABILITIES <br> ![image](https://user-images.githubusercontent.com/45914355/137172827-7af7f31a-ba76-46ed-a993-4701bead44ce.png) <br><br> EXAMPLE... <br> Eighteen patients are each randomly allocated to one of three groups; there are six to a group. The first group is treated with Drug A and the second with Drug B. Patients in the third group are treated with a placebo.  The percentage of patients in placebo groups who drop out might be about 14%. <br>(a) Using this estimate for the value of the parameter p in a binomial model, calculate the probabilities of the following events for the placebo group in the present study. <br> ![image](https://user-images.githubusercontent.com/45914355/137176249-3bf74de9-e250-45cc-b08a-9b374e026230.png) ![image](https://user-images.githubusercontent.com/45914355/137176310-ca470b82-6a0e-4c28-8ee9-eb8c87632921.png)|
|Code/Other|..|

|<img width=75/>|Binomial Probability Distribution (cumulative distribution function) <br> (probability of flipping less than 14 heads in 20) <img width=725/>|
|---|---|
|Detail|Values within a certain range <br>|
|Example| If W ∼B(7, 0.6), find the probability P(W ≤ 1). <br> ![image](https://user-images.githubusercontent.com/45914355/137224406-c925cf5e-49d2-488c-9f5a-a44e7fb153c5.png) <br><br> Consider the number of people, Y say, who were considering leaving London, out of a random sample of size 3. The distribution of Y was modelled as B(3, 1/3). What is the probability that either none of, or all of, the people in the sample were considering leaving London? <br> ![image](https://user-images.githubusercontent.com/45914355/137224499-fff856a5-f441-4f3c-a5fa-161b7e4f0486.png)<br><br> If X∼B(6, 0.8), find the probability P(X >4). <br> ![image](https://user-images.githubusercontent.com/45914355/137224543-9a58186c-d648-47dc-89ee-180943518b83.png)|
|Code/Other|..<br>|

|<img width=75/>|Geometric Probability Model (how many trials until we get a success) <img width=725/>|
|---|---|
|Detail|![image](https://user-images.githubusercontent.com/45914355/137298318-7acca9b1-9d76-45d1-bad8-1429da543dde.png)|
|Example|What is the probability that you start playing with the first roll of the die? <br> P(N = 1) = p = 1/6 = 0.167 <br> What is the probability that you start playing only with your second roll of the die? <br> P(N = 2) = (1 − p) p = 5/6 × 1/6 = 5/36 = 0.139. <br> What is the probability that you start playing only with your eighth roll of the die? <br> P(N = 8) = (1 − p)*7p = (5/6)*7 × 1/6 = 0.047 <br> Note X = 3 if the first two trials are failures and the third is a success. <br> As shown below, most likely to get a success on the 1st attempt, and then P decreases <br> ![image](https://user-images.githubusercontent.com/45914355/137300003-4f78a64c-aa8c-481f-ba80-bd0a2ee4248c.png) <br><br> Suppose that the proportion of defective silicon chips leaving a factory’s assembly line is 0.012. A quality inspector collects a random sample: she examines chips until she finds a defective one. What is the probability that she examines exactly ten chips? <br> ![image](https://user-images.githubusercontent.com/45914355/137300352-4a81629b-8db7-4dfe-a384-a912fd57bb4e.png)|
|Code/Other|..<br>|


|<img width=75/>|Geometric Probability Model - cdf (more/less that n trials until we get a success) <img width=725/>|
|---|---|
|Detail|![image](https://user-images.githubusercontent.com/45914355/137301169-df6a1872-cb65-4619-8bcd-a0006cff06cf.png)|
|Example| Let N be the number of rolls of the die needed to obtain a six; then N ∼ G (1/6). <br> What is the probability that you will have to roll the die at most four times? <br> ![image](https://user-images.githubusercontent.com/45914355/137301926-92d22cc3-2547-427c-b5e1-a6741eb155b9.png) <br><br> What is the probability that you will have to roll the die fewer than ten times? <br> ![image](https://user-images.githubusercontent.com/45914355/137301965-d15ed0a4-9d78-49a6-8f1f-293d895a21eb.png) <br><br> What is the probability that you will still be waiting to start playing after five rolls of the die? <br> ![image](https://user-images.githubusercontent.com/45914355/137302040-5ba78cd0-78d0-4a82-baf1-a445b360e01b.png) <br><br> The proportion of defective silicon chips leaving a factory’s assembly line is 0.012. The quality inspector collects a daily random sample. She examines sampled chips in the order in which they come off the assembly line until she finds one that is defective. She decides that she will halt production if fewer than six chips need examining. What percentage of her daily visits result in a halt in production? <br> ![image](https://user-images.githubusercontent.com/45914355/137302561-785602c7-e543-4223-91ce-81f6fee754e1.png) <br><br> EXAMPLE... <br>  Suppose that the probability of a boy is 18/35 and that of a girl is 17/35. <br> What is the distribution of Y, the size of such a family? <br> ![image](https://user-images.githubusercontent.com/45914355/137313999-b30c7dcf-45d9-4e54-a6f2-854d93962e60.png) <br> <br> What proportion of completed families would contain the following? <br> (i) Two children <br> ![image](https://user-images.githubusercontent.com/45914355/137314050-a3075ff8-29e6-4e61-b5a5-75a4cda1798c.png) <br> <br>  (ii) Four children. <br> ![image](https://user-images.githubusercontent.com/45914355/137314087-3303dde5-d6ad-4c26-b984-23dfbbd83776.png) <br> <br>  What proportion of completed families would contain fewer than four children? <br> ![image](https://user-images.githubusercontent.com/45914355/137314111-e5608a8b-9f49-4da6-80e9-c52cb465a2ca.png)|
|Code/Other|..<br>|

|<img width=75/>|Poisson Probability Distribution  - pmf <br> (number of possible outcomes is very large / infinite so p is small) <img width=725/>|
|---|---|
|Detail|![image](https://user-images.githubusercontent.com/45914355/137332304-ff17e89b-a600-480f-857c-b7cd21b33033.png)|
|Example|Number of claims made to an insurance company - distribution can be modelled by a Poisson distribution with parameter λ = 0.5 (note that lambda is same as variance). <br> Probability that no claims are made <br> ![image](https://user-images.githubusercontent.com/45914355/137336483-be1d73af-d995-44d7-a96a-b4c0874e232f.png) <br><br> Probability that one claim is made <br>![image](https://user-images.githubusercontent.com/45914355/137336543-0cc6afea-d057-415c-ba85-b1d14dcb82b5.png) <br><br> probability that more than one claim is made <br> ![image](https://user-images.githubusercontent.com/45914355/137336584-66e52a57-bf38-416c-a88f-65521e968d47.png) <br><br> ![image](https://user-images.githubusercontent.com/45914355/137343528-7af50150-3942-4c50-8400-d742e7ea74ae.png) <br> ![image](https://user-images.githubusercontent.com/45914355/137343690-24e17806-7e76-4acd-aa92-05b7c5cefe88.png)|
|Code/Other|..<br>|

|<img width=75/>|Uniformity - discrete uniform distribution <img width=725/>|
|---|---|
|Detail|Any outcome as likely as any other <br> ![image](https://user-images.githubusercontent.com/45914355/137344802-07c5baf6-518d-4430-a7fb-651ff5748611.png)|
|Example|..|
|Code/Other|..<br>|

|<img width=75/>|Uniformity - discrete uniform distribution - cdf <img width=725/>|
|---|---|
|Detail|![image](https://user-images.githubusercontent.com/45914355/137345485-5f7a4b95-ca51-4bf8-b2d4-155633259747.png)|
|Example|In a bingo game of balls 1 to 90, with Y being the first ball drawn...<br> Write down the p.d.f. and c.d.f. of Y.<br> ![image](https://user-images.githubusercontent.com/45914355/137346354-51c919ab-da2b-464e-8755-a78c27b23250.png) <br><br> What are P(Y ≤ 20) and P(Y ≤ 35)? Hence determine P(21 ≤ Y ≤ 35).<br> ![image](https://user-images.githubusercontent.com/45914355/137346476-558f8db6-60df-4121-a03d-ffef5595c3f0.png)|
|Code/Other|..<br>|

|<img width=75/>|Continuous uniform distribution - pdf <img width=725/>|
|---|---|
|Detail|![image](https://user-images.githubusercontent.com/45914355/137347598-ec627f20-127c-47b5-ad63-2de2267f758f.png)|
|Example|One fault in 40m long cable.  X is the meters along the cable to the fault.  What is the pdf? <br> ![image](https://user-images.githubusercontent.com/45914355/137348028-642c2b52-eda8-4c66-9346-77bd10fb67ed.png)  <br><br>  This time the cable is difficult to get to between 20 and 30 meters - what is probability that fault is in this difficult to access part? <br> ![image](https://user-images.githubusercontent.com/45914355/137348461-ba45adac-adee-4122-a5e6-d630a0d0114c.png) <br><br> Or in 100m cable, the fault is somewhere between 50m and the end of the cable <br> ![image](https://user-images.githubusercontent.com/45914355/137348969-8b542447-cd31-42ba-85d9-7eb173ad1bcc.png)|
|Code/Other|..<br>|

|<img width=75/>|Continuous uniform distribution - cdf <img width=725/>|
|---|---|
|Detail|![image](https://user-images.githubusercontent.com/45914355/137349172-25c5f833-4feb-4237-a132-0da1a3363acb.png)|
|Example|A single fault in a cable of length 100 m, and assume that X ∼ U(0, 100). Use the c.d.f. of X to obtain the following probabilities- <br>The probability that X is less than 25 m<br> ![image](https://user-images.githubusercontent.com/45914355/137350396-ebb7c188-cb12-4141-8287-0954273bece2.png) <br><br> The probability that X is more than 75 m <br> ![image](https://user-images.githubusercontent.com/45914355/137350438-035fc4a3-58f7-4365-b474-7f19656b84f9.png) <br><br> The probability that X is between 15 m and 35 m <br> ![image](https://user-images.githubusercontent.com/45914355/137350485-3c76a609-72b1-45af-b187-16da7ecf2b18.png) <br><br> A patient spendsin the waiting room at a dentist’s surgery varies between 2 minutes and 20 minutes. The random variable W represents the time a patient has to wait. <br> ![image](https://user-images.githubusercontent.com/45914355/137350826-f69c38e7-3bec-4019-ab00-276c41085249.png) <br> ![image](https://user-images.githubusercontent.com/45914355/137350898-b4f36c73-e4e1-4667-8e7c-7896a5aa506f.png)|
|Code/Other|..<br>|

## Population means and variances

|<img width=75/>|The mean of a discrete distribution <img width=725/>|
|---|---|
|Detail|![image](https://user-images.githubusercontent.com/45914355/141538620-e414553b-4561-4d76-bbc2-44a891266018.png) <br>  ![image](https://user-images.githubusercontent.com/45914355/141539980-ac64742a-c236-499d-a625-43a8ee3f5216.png) <br> ![image](https://user-images.githubusercontent.com/45914355/141541030-4e950307-95a1-42fb-a912-afd00c3142c7.png)<br> ![image](https://user-images.githubusercontent.com/45914355/141543424-0c1245ea-c3d6-4773-b72c-9dddd0a62c01.png) <br> ![image](https://user-images.githubusercontent.com/45914355/141593461-bd749d2f-27e1-4f6f-901c-c76a9fb0da44.png) <br> ![image](https://user-images.githubusercontent.com/45914355/141593505-80e6dfe0-8043-4f9f-8fa6-cf7f5c249f8e.png)|
|Example|The population mean in the discrete case... <br> ![image](https://user-images.githubusercontent.com/45914355/141538900-20d3803c-1b8f-4287-a82c-b13ec25d74c5.png) <br> (a) Find the mean number of children in UK families with at least one dependent child in 2012.<br> (a) The total number of families in the UK with at least one dependent child in 2012 was 3700000+ 3000000+ 1100000 = 7800000. The mean family size is therefore <br> ![image](https://user-images.githubusercontent.com/45914355/141539299-886441b0-700f-4444-9992-c793fe5e6e89.png) <br><br> The mean of a bernoulli distribution... <br> (a) What is the mean score resulting from a toss of a fair coin, if we score 1 for heads and 0 for tails?<br> ![image](https://user-images.githubusercontent.com/45914355/141540789-154d78b3-314e-4c80-8eea-a34b8954d9cd.png) <br> (b) Suppose that a random variable X is defined to take the value 1 when an unbiased die shows a 3 or a 6, and 0 otherwise. The probability distribution for X is given by<br> ![image](https://user-images.githubusercontent.com/45914355/141540676-0d64c7db-ce98-42c3-a9c0-c299787aa7b1.png) <br> What is the mean of the distribution of X? <br> ![image](https://user-images.githubusercontent.com/45914355/141540829-e0985190-05a0-4922-911f-a6a777ffb424.png) <br><br> The mean of a binomial distribution...<br> Each of the following situations involves a random variable with a binomial distribution. Use Equation (6) to find the mean in each case.<br> (a) The probability that an item from a production line is defective is 0.01. What is the expected number of defective items in a sample of 100 items taken from the production line?<br>(a) The number of defective items in a sample of size 100 has a binomial distribution, B(100, 0.01). So the mean number of defective items in a sample of size 100 is np = 100 × 0.01 = 1.<br>(b) The probability that an archer hits the centre of the target with each arrow that she shoots is 3/4. Find the mean number of arrows that hit the centre of the target in 10 shots.<br>(b) The number of arrows that hit the centre of the target has a binomial distribution, B(10, 3/4). So the mean number of arrows out of 10 that hit the centre of the target is np = 10 × 3/4 = 7.5<br>(c) The probability that a tennis player wins each match he plays against a friend is 0.7. Find his expected number of wins if he plays five matches.<br> (c) The number of wins in five matches has a binomial distribution, B(5, 0.7). So the player’s expected number of wins in five matches is np = 5×0.7 = 3.5. <br><br> The mean of a geometric distribution... <br> The probability that a darts player hits the bull’s-eye with each dart that she throws is equal to p. This probability is constant from dart to dart, so if she throws several darts, the throws may be regarded as a sequence of independent Bernoulli trials. <br> (a) In 50 attempts, the player hits the bull’s-eye on 12 occasions. What would you estimate the value of p to be?<br> (a) The proportion of darts that hit the bull’s-eye is 12/50 = 0.24. So an estimate of p is 0.24.<br> (b) The numbers of bull’s-eyes obtained in each of ten sequences of 20 throws are as follows. 4 10 2 6 5 5 9 3 6 4 Use these data to obtain an estimate for the value of p.<br>(b) The total number of darts that hit the bull’s-eye out of the 200 throws is 4 + 10 + · · · + 4 = 54, so an estimate of p is 54/200 = 0.27. <br>(c) The number of throws needed to obtain a bull’s-eye was recorded on 30 occasions. The data are given in Table 6. Use these data to obtain an estimate of p.<br>![image](https://user-images.githubusercontent.com/45914355/141590065-938e7eb2-9ff4-470f-8d39-867933cc98be.png)<br> (c) The sample mean is <br> ![image](https://user-images.githubusercontent.com/45914355/141592989-23b64505-8f7d-47ab-b959-282c9328de6a.png) <br>So an estimate of p is 1/4 = 0.25. <br><br> The mean of the poisson distribution... <br> (a) If X is the number of claims on a motor insurance policy over a 5-year period and follows the Poisson distribution with parameter λ = 0.5, what is E(X)?<br>(a) E(X) = 0.5.<br>(b) If Y is the number of yeast cells found in a randomly chosen small square on a microscope slide and follows the Poisson distribution with λ = 0.6825, what is E(Y )?<br>(b) E(Y ) = 0.6825<br><br> |
|Code|..<br>|

|<img width=75/>|The mean of a continuous distribution <img width=725/>|
|---|---|
|Detail|![image](https://user-images.githubusercontent.com/45914355/141595211-b8000b75-983f-463f-814a-2ffc7d3b19db.png) <br> As you can see, the technique of integration is required for the calculation of the mean of a continuous random variable, as it was for the calculation of probabilities and of the cumulative distribution function for continuous random variables. The differences here are that you must remember to include an extra ‘x’ in the integrand (the quantity that you are integrating) and to perform the integration over the entire range of X. <br><br> ![image](https://user-images.githubusercontent.com/45914355/141595317-7bf26837-483f-4514-bc29-1c19081d166c.png)|
|Example|Means of continuous distributions...<br>(a) Consider the distribution with p.d.f. f(x) = 3x^2, 0 < x < 1. Find the mean of this distribution.<br> ![image](https://user-images.githubusercontent.com/45914355/141595561-039cc23e-c024-455b-a4a9-8bb7105c597a.png) <br> (b) Consider the distribution with p.d.f. f(x) = 0.6x^2 + 0.2x−0.7, 1 < x < 2. Find the mean of this distribution.<br> ![image](https://user-images.githubusercontent.com/45914355/141595586-48fd2c56-8b87-4b57-aee0-1afad5b9d417.png)<br><br> Means of continuous uniform distributions...<br>(a) In position, X, a fault in a cable of length 40 metres might be modelled by a continuous uniform distribution on (0, 40). What is the mean position of such a fault?<br> We use the fact that the mean is given by (a + b)/2, so (a) E(X) = (0 + 40)/2 = 20. <br>(b) What is the mean of a random variable Y which follows the standard continuous uniform distribution with a = 0, b = 1?<br> (b) E(Y ) = (0 + 1)/2 = 1/2.|
|Code|..<br>|