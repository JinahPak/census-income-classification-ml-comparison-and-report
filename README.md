# census-income-classification-ml-comparison-and-report

*- The traget audience for this report is non-AI or ML professionals who don't have any computer science backgrounds*

*- Omitted many technical terms and adjusted the difficulty of reading to "easy" by adopting a blog format*

*- I, @Jinah Pak wrote this report draft myself though I may receive AI assistance to refine and polish in the future if needed*

We have historically piled some factors that affect how much income an individual possibly earns in free market economy. People always look for opportunities to maximize chances to earn more and increase their financial assets. We might be able to get some hints from this past dataset looking at conditions/features of individuals in the dataset. Even though this dataset is considered "old" but still worth looking since the finance or economy is one of the fields that is slow to change so there are still many overlapped aspects that we would want to consider to know the "secret."

The topic if an individual specifically earns more or less than 50k yearly as salary shows the effectiveness of Binary Classification in this type of problem. Binary Classification is, just as the name refers to, Binary Classification classifies a matter into either yes (1) or no (0). It could be black (1) or white (0), greens (1) or meat (0), winter (1) or summer (0). The classes can be named after anything as long as they are only two.

Before getting in, I would like to introduce today's dataset which you can also download or take a close look on/from Kaggle. " This data was extracted from the 1994 Census bureau database by Ronny Kohavi and Barry Becker (Data Mining and Visualization, Silicon Graphics). A set of reasonably clean records was extracted using the following conditions: ((AAGE>16) && (AGI>100) && (AFNLWGT>1) && (HRSWK>0)). " (Kaggle, https://www.kaggle.com/datasets/uciml/adult-census-income). The dataset shows if these people's yearly income go over 50k or not considering factors such as workclass, education, sex, occupation, marital status, and etc.

Also, before using this dataset to machine learning models, it's important to have some extent of exploratory data analysis (EDA) by just looking carefully and thinking critically focusing on possible cause and result. The most conspicuous thing we can find right away is "capital.gain" was set 0 for the most of people. This sounds a bit odd but for now we are gonna move on. On top of that, conveniently, Kaggle has a feature to do this like in the first visual. When we look at the first visual, we realize imbalance in between the number of people who earn more than 50k and the number of people who earn less than 50k. The number of people who earn more than 50k is significantly lower compared to the other group. 

<img width="942" height="191" alt="image" src="https://github.com/user-attachments/assets/e5d311f2-862d-4622-b48a-fa0996b44edc" />


Now I generated some graphs out of the dataset before having some preprocessing done to see the overall data in a graph format (Histograms). Some data features are not easy to literally reflect to the graph or there are some missing parts throughout the dataset too. We fill up those are empty, convert categories into numbers, and scale numericals Then we can look at specific categories to see which factor affects the most to the result like this. First of all, age. While the age of people who earn more than 50k is fairly evenly distributed, the younger people take much larger percentage than any other age group that earn less than 50k, which naturally makes sense to us. <img width="629" height="457" alt="image" src="https://github.com/user-attachments/assets/f599804b-db62-4886-a911-7bc1c6fb51db" />

Next, the third visual shows the relationship in between eduction and earning. The orange sticks show that higher earners likely to have more income compared to people who have less education than them.
<img width="726" height="507" alt="image" src="https://github.com/user-attachments/assets/13b010f7-1e09-42e1-ba5d-02fcaa9bd287" />

It's time to build a model that enables to predict if a new individual could earn more than 50k. We have a lot of types of algorithm for the model we can choose from, but for this case, I went for Decision Tree, KNN and RBF SVM. Decision Tree is like a person who asks True/False question to find a pattern out of those, KNN finds the neighbours to consider the target as its neighbours. RBF SVM uses some parameter to adjust the sensitivity to maximize the effectiveness of the model. For all models, I used cross validation method to split, train and test the data. Here, out of all models, RBF SVM shows the highest change of success for prediction at 0.852 when kNN is 0.836 and decision tree is 0.813 without much overfitting.

However, we should be aware that there are some limits here in the dataset itself and don't entirely trust the result literally. As I mentioned earlier, this dataset is old, which means there must be some cultural/historical bias. Also, as we noticed about "capital.gain" earlier in EDA, this wouldn't neccessarily accurately reflect personal financial situation if an individual decides to move around their capitals to do something so it's 0. Obviously, models wouldn't consider about behind stories and possibly generate some wrong analysis about it. Lastly, there are many missing data. Even if we filled the gaps for the sake of model prediction, still that doesn't accurately reflect the individual reality to the conclusion. Therefore, It's always good to be aware of those limits when you see predictions from machine learning models.


(This report and codes given were written by @Jinah Pak but .ipynb file and structures were given by @UBC CPSC330 team)
