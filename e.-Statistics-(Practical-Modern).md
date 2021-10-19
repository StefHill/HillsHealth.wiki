## Populations and Models

|<img width=75/>|Mean, var and std dev of Discrete (pmf) and Continuous (pdf) <img width=725/>|
|---|---|
|Detail|![image](https://user-images.githubusercontent.com/45914355/137644645-f8f71f27-26c9-48da-8c7d-b6aa6f1f48ba.png)|
|Example|Of the 1762 admissions for asthma at the Nottingham hospital, 500 were admitted for less than a day. <br> Identify a suitable model for the number of patients admitted for less than a day in a sample of 1762 admitted for asthma. Use the data for the Nottingham hospital to estimate the values of the parameters <br> ![image](https://user-images.githubusercontent.com/45914355/137645388-1e51ff3c-2c5d-4d85-a9fc-a9e06e07d153.png) <br> Calculate the mean and variance <br> ![image](https://user-images.githubusercontent.com/45914355/137645394-5c5eea98-142c-48ca-b272-6ac7602077ed.png) |
|Code|σ or S - standard dev <br> σ*2 - variance <br> μ - mean <br> E(x) - expectation of X <br> ^ over mean or P - estimate of mean or estimate of probability|

|<img width=75/>|Discrete (pmf of different distributions) <img width=725/>|
|---|---|
|Detail|![image](https://user-images.githubusercontent.com/45914355/137645320-d9ae8770-4190-43d1-94e0-5f08d9896c6e.png)|
|Example|..|
|Code|..|

|<img width=75/>|Continuous (pdf of different distributions) <img width=725/>|
|---|---|
|Detail|![image](https://user-images.githubusercontent.com/45914355/137644771-1c94306e-5b53-425c-83f7-b37cc3074e66.png)|
|Example|..|
|Code|..<br>|

|<img width=75/>|Central Limit Therom <img width=725/>|
|---|---|
|Detail|Central limit therom - the more random samples then the closer we will get to a normal distribution <br> ![image](https://user-images.githubusercontent.com/45914355/137922206-c95dfb41-cf15-46c4-8538-0b68c6480b77.png) <br><br> Sampling distribution of the mean - distribution of the mean for all possible samples of size n from the population.  Values include... <br> Mean of the Sampling Dist - ![image](https://user-images.githubusercontent.com/45914355/137922733-b362acd2-8da5-4f3d-b12f-5ba6d82a050c.png) <br> Variance of the sampling dist - ![image](https://user-images.githubusercontent.com/45914355/137922841-5b66124a-51b5-4fd8-a659-7b3950aca3ff.png) <br><br> Std deviation/standard error of the sampling dist - σ/√n or s/√n|
|Example|The number of admissions for asthma on each of 1643 days with the sample variance is 1.285. Estimate the standard error of the mean daily number of admissions - <br> ![image](https://user-images.githubusercontent.com/45914355/137926189-ccb99a15-ebb8-4bc9-b311-4f6fddb65573.png) |
|Code|..<br>|

|<img width=75/>|Confidence Intervals <img width=725/>|
|---|---|
|Detail|![image](https://user-images.githubusercontent.com/45914355/137929138-d856684b-0831-4d18-a472-c4ac7f9d9e1d.png) <br><br> Confidence interval from a proportion of the sample - <br> ![image](https://user-images.githubusercontent.com/45914355/137937184-b73c51ec-f131-4d4e-b679-5ce119f59c21.png)|
|Example|For example, to find the quantile required for a 95% confidence interval, proceed as follows. For 100(1 − α) = 95, α = 0.05, so 1−α/2 = 1−0.05/2 = 0.975, and hence the 0.975-quantile is required. From quantile tables, this is 1.960. Thus, for a 95% confidence interval, z = 1.960. <br><br> ![image](https://user-images.githubusercontent.com/45914355/137929693-1d39a43b-aa90-4cc7-866d-75e59431a940.png) <br><br> Estimate of p for the underlying proportion of females among persons admitted for asthma is as follows (1762 asthma cases admitted to hospital. Of the 1761 cases for whom gender was recorded, 907 were female - <br> ![image](https://user-images.githubusercontent.com/45914355/137939274-9d5046e4-7a91-4716-8e11-adf3ba7334c0.png) <br> 95% confidence interval for p is ... <br> ![image](https://user-images.githubusercontent.com/45914355/137939633-25998300-7608-4a9f-bfa3-7bcff458aa6f.png) <br> Q. From population statistics, it is known that the proportion of females among residents in Nottingham was 0.4976 during the period when the data were collected. Using the plausible range interpretation, comment on whether females are more or less likely than males to be admitted to hospital for asthma in Nottingham <br> A. The value 0.4976 is included in the 95% confidence interval, and hence is plausible at the 95% confidence level. Thus it is plausible that the gender distribution of asthma cases admitted to hospital is the same as the gender distribution of the general population. This does not suggest that females are any more or less likely than males to be admitted to hospital for asthma.|
|Code|..<br>|

|<img width=75/>|Significance Testing <img width=725/>|
|---|---|
|Detail|![image](https://user-images.githubusercontent.com/45914355/137941367-723e4f5d-3bfe-4811-aba3-b7f6922ecea2.png) <br> ![image](https://user-images.githubusercontent.com/45914355/137941477-f15ec3ed-0309-4d64-a49d-ed2fc01fca39.png)|
|Example|![image](https://user-images.githubusercontent.com/45914355/137945251-4788f4c3-a5f0-40aa-95d4-7df04e12d8b9.png) <br> ![image](https://user-images.githubusercontent.com/45914355/137945517-6b20ecd9-8f96-48fe-9f6b-9999400e7d4c.png) <br> ![image](https://user-images.githubusercontent.com/45914355/137945579-3c58fdeb-089a-46c5-896a-03e53c35df0a.png) <br> xxxxxx <br> ![image](https://user-images.githubusercontent.com/45914355/137945306-73dcf65e-5c69-410c-9de2-19fef78c28e6.png) <br> ![image](https://user-images.githubusercontent.com/45914355/137945625-014f7c42-e0ec-491d-81a8-0e464f95f96e.png) ![image](https://user-images.githubusercontent.com/45914355/137945674-82dfc9c7-3f3c-4e56-8176-817a21291b7a.png)|
|Code|..<br>|