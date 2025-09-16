# My-First-Python-Project-Titanic-Data-Exploration-Insights-Dashboard
This project explores the Titanic dataset using Python to demonstrate core data analysis, visualization, statistical testing, and dashboarding skills. The analysis uncovers patterns in survival rates across demographic and socio-economic groups while showcasing how raw data can be transformed into meaningful insights.
The sinking of the Titanic is one of the most well-known tragedies of the 20th century. Beyond the historical narrative, the disaster presents a powerful dataset that allows us to uncover stories hidden in numbers. For my very first Python project, I chose to work with the Titanic dataset because it provided the perfect blend of history, human curiosity, and data-driven discovery. This project became my starting point in data science, where I explored, visualized, and modeled survival patterns using Python.
# Setting Up the Tools
Importing my library To begin, I worked within Google Colab, taking advantage of Python's powerful data science libraries. I imported essential tools such as Pandas for data manipulation, NumPy for numerical computations, Matplotlib and Seaborn for static plots, and Plotly Express for interactive charts. For statistical testing, I used SciPy's Chi-square test to check relationships between categorical variables such as gender and survival. I also incorporated scikit-learn, which allowed me to split the dataset into training and testing sets, build a Logistic Regression model, and evaluate it using metrics like accuracy score, confusion matrix, and classification report. These tools formed the foundation for transforming raw data into meaningful insights.
<img width="800" height="269" alt="image" src="https://github.com/user-attachments/assets/adb3c079-9a75-47d7-a60d-c881605903a8" />

# Exploring the Dataset

<img width="800" height="406" alt="image" src="https://github.com/user-attachments/assets/dfdcd361-4af2-40a3-bced-85bbd0d2a8d1" />

After loading the Titanic dataset, I began with exploratory steps: printing the first few rows to "meet" the passengers, using .info() to check the structure of the data, and applying .describe() to view descriptive statistics such as mean, median, percentiles, and standard deviation. I also identified missing values, which are like gaps in the story. This initial exploration provided an essential overview of the dataset's quality and characteristics.
# Handling Missing Values

Use of Isnll().sum()To check for missing data, I used Titanic.isnull().sum(). This showed which columns had gaps that needed attention. Missing data is like holes in a story - so I needed to know where they were before analyzing further.

<img width="633" height="372" alt="image" src="https://github.com/user-attachments/assets/3f5eb958-8b54-4c6a-b99b-bb677f1203fb" />

Visualizing Distributions

Code for VisualizationNext, I created distribution plots to see how some key variables looked. Firstly, the Age Distribution was used to reveal the age spread of passengers. Secondly, the Fare Distribution was used to show the range of ticket prices. These visualizations helped me understand the diversity of passengers - from young children to wealthy first-class travelers.

<img width="800" height="198" alt="image" src="https://github.com/user-attachments/assets/a220f534-78ec-4af3-bfc6-d86d6dc5a110" />

# Age Distribution

The data revealed that most passengers were in their 20s and 30s, with a peak between ages 20 and 25. There were fewer very young children under 10 and only a handful of elderly passengers over 60. The curve was right-skewed, showing that the Titanic was filled mostly with younger adults, reflecting a typical passenger demographic of that era, people seeking opportunity or adventure across the Atlantic.

<img width="800" height="547" alt="image" src="https://github.com/user-attachments/assets/fe8f9f1c-b247-41f5-b5ba-25af47b66bc2" />

# Fare distribution

I examined the Fare distribution, which was also strongly right-skewed. Most passengers paid fares below 50 units, corresponding to third-class tickets. Only a small minority paid very high fares, often exceeding 200 units, representing wealthy first-class passengers who could afford luxury. The density curve confirmed that the Titanic was largely populated by working-class travelers, with first-class passengers standing out as outliers of privilege.

<img width="800" height="541" alt="image" src="https://github.com/user-attachments/assets/ab2d6e8e-ee6a-425b-93b1-7782df6d811c" />

# By combining these findings, an important connection emerged: survival probability differed across both age and fare. Younger passengers, especially children, were sometimes prioritized during evacuation. Meanwhile, passengers who paid higher fares were usually in first class, which granted them better access to lifeboats and a higher chance of survival. This intersection of youth and wealth revealed how social and practical factors influenced survival outcomes.

# Who Survived?

I wanted to know who had better chances of survival. So I drew bar charts based on Gender vs Survival, Passenger Class vs Survival, and Embarkation Port vs Survival. The results were eye-opening. Survival wasn't random - it was influenced by factors like class and gender.

<img width="800" height="204" alt="image" src="https://github.com/user-attachments/assets/8ec1982d-8aa0-4998-b19c-30d9aaf5408b" />, 
#Code of WHO SURIVIVED?

# Survival Gender

The most striking results came when analyzing gender and survival. The data showed that the majority of males did not survive, with only a small fraction making it. In contrast, females had a much higher survival rate, with most women surviving compared to those who did not. This stark difference reflected the "women and children first" evacuation policy that shaped the Titanic's rescue efforts. The insight was clear: gender was one of the strongest determinants of survival, with females having far better chances than males.

<img width="800" height="638" alt="image" src="https://github.com/user-attachments/assets/b97ee26c-2f91-4f5b-b249-6042a09365c4" />

# Survival by class

Another critical factor was passenger class. First-class passengers had a greater number of survivors than non-survivors, demonstrating that wealthier individuals had higher survival chances. In the second class, survival and non-survival were nearly equal, while in the third class, the majority perished with only a small fraction surviving. This analysis highlighted that social class heavily influenced outcomes. Survival was not random; it was systematically shaped by both gender and class. Females were favored, and first-class passengers were favored, a finding that closely aligns with historical accounts of the Titanic disaster.

<img width="800" height="638" alt="image" src="https://github.com/user-attachments/assets/cd541a40-e042-4d79-88ad-4c128f83168a" />

# Survival by Embarkation Port 

<img width="800" height="638" alt="image" src="https://github.com/user-attachments/assets/f34b25e1-8d15-4cdc-af6d-56ce20aa09a4" />

This chart reveals that survival chances on the Titanic varied notably by port of departure, reflecting underlying class and socio-economic differences among passengers. Southampton, the largest embarkation point, saw the highest number of deaths, as many of its passengers were third class and faced restricted access to lifeboats. In contrast, Cherbourg passengers had the highest survival rate, with more survivors than non-survivors, likely because many were first-class travelers with better access to safety. Queenstown, though contributing the smallest group of passengers, also recorded more deaths than survivors, again reflecting the vulnerability of predominantly third-class travelers. Overall, the data underscores that embarkation port indirectly influenced survival outcomes, largely because it was linked to the social class of passengers.
The main insight from the Titanic survival data is that survival was strongly influenced by social and demographic factors rather than chance alone. Passengers in higher social classes (first class) had significantly better survival rates than those in second and especially third class, reflecting greater access to lifeboats and proximity to safety. Children and women were more likely to survive than adult men, consistent with the "women and children first" evacuation practice. Survival also varied by embarkation port, with Cherbourg passengers - who were more likely to be wealthier, first-class travelers - having the highest survival rates, while passengers from Southampton and Queenstown, where many third-class travelers boarded, suffered higher mortality. In essence, the survival data highlights the intersection of class, age, gender, and point of embarkation, showing that social and structural inequalities played a decisive role in determining who lived and who perished.

# Statistical Testing

<img width="800" height="233" alt="image" src="https://github.com/user-attachments/assets/047e6c56-18d7-48bc-a356-937393a89ce1" /> 
# Code for Statistical Testing

I built a correlation heatmap for numerical features such as Survived, Passenger Class, Age, Siblings/Spouses Aboard (SibSp), Parents/Children Aboard (Parch), Fare, Adult Male, and Alone. This gave me a bird's-eye view of how different variables related to each other and survival. To test relationships between variables, I used a scatterplot to test the relation between Fare and Age by Survival, and I also used the Chi-square test to test between Sex vs Survival, and checked if gender had a statistically significant effect on survival.

<img width="800" height="551" alt="image" src="https://github.com/user-attachments/assets/3dc3a009-599a-487c-88cd-6af538cc209c" /> 
# Correlation Heatmap

The correlation heatmap shows that being male had the strongest negative impact on survival, while higher fares and first-class status increased the likelihood of living. Age had only a weak effect, with younger passengers slightly advantaged, while family presence offered small benefits compared to traveling alone. These findings highlight that social and economic factors played a more decisive role in determining survival outcomes than individual characteristics such as age or family ties.

<img width="800" height="638" alt="image" src="https://github.com/user-attachments/assets/84d07c33-6134-4eec-b51c-0e2d3ed79347" />

The scatterplot of fare versus age reinforces these patterns, showing that survivors were more concentrated among wealthier passengers who paid higher fares, while non-survivors dominated the lower fare range. Although survival occurred across all ages, younger passengers were more frequently represented among those who lived, reflecting the "women and children first" policy.

# Chi-square Test - Sex vs Survival  Chi2: 260.71702016732104 p-value: 1.1973570627755645e-58

The Chi-square test between sex and survival further strengthens these insights, confirming a very strong statistical association between gender and survival chances
# Overall, these analyses bring to light the interplay of social and demographic factors that determined survival on the Titanic. Gender was the most powerful predictor, with women surviving at far higher rates than men. Wealth and class also played an important role, as passengers in first class and those who paid higher fares had greater access to lifeboats and safety. Age carried some influence, particularly favoring younger passengers, while being alone reduced one's chances compared to traveling with family. Together, these findings show that survival was not random but was deeply structured by social inequalities and circumstances on board.

# Age Categorization

To dig deeper, I created age categories: 
14–21 → Category 1
22–26 → Category 2
27–31 → Category 3 …and so on, until I had seven categories.

<img width="800" height="277" alt="image" src="https://github.com/user-attachments/assets/263a159d-4510-4408-a7d2-6f919fa15b68" />

I then created a new Age Category column in the dataset, displayed the first 10 rows to confirm, built a frequency table to see how many passengers fell into each age group, and plotted a bar chart (X = Age Category, Y = Frequency). This revealed which age groups were most represented on the Titanic.

<img width="800" height="221" alt="image" src="https://github.com/user-attachments/assets/2035d109-68c4-4a4f-91c9-d0801c0136b8" />
#Code for frequency table 







