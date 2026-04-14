# Titanic
This project analyzes survival outcomes from the Titanic disaster using data modeling and interactive visualization in Power BI. The objective is to identify and communicate key drivers of survival, focusing on demographic and socio-economic factors such as gender, age, passenger class, and fare. 

DATA SOURCES
•	Kaggle dataset: Titanic – Machine Learning from Disaster 
•	Supplementary reference data: Encyclopedia Titanica 

DATA PREPARATION & LIMITATIONS
Scope of Data
The dataset contains 891 passenger records, representing approximately 40% of the total passenger population. As a result, findings should be interpreted as indicative rather than definitive.

Missing Data
Several variables contain significant gaps:
• Deck (~77% missing) 
• Cabin (~78% missing) 
• Age (~21% missing) 
Due to this, certain dimensions (e.g., deck-level analysis) were excluded from key insights.

Data Quality Considerations
Fare values were recalculated on a per capita basis to improve interpretability; a portion of records was identified as inconsistent. 
Ticket and embarkation data are largely complete, with only minor gaps. 

Feature Engineering
To enhance analytical usability:
Age was segmented into categories: Child (0-10), Adolescent(11_17), Young Adult (18-25), Adult (26-55), Senior (56+). This approach incorporates historical context, reflecting that age perception in the early 20th century differed from modern standards. For example, individuals aged 15, considered minors today, may have been treated as adults during the evacuation process. The “Young Adult” category was introduced to better capture a segment of passengers who, while legally adults, may have still been socially or economically vulnerable (e.g., unmarried women or early-career men).
Family size was derived from existing variables 
A proxy for marital status (female passengers) was inferred from naming conventions, with acknowledged limitations 

DASHBOARD STRUCTURE
The report is structured into seven analytical sections:
1)	Introduction – Context and navigation 
2)	Passenger Overview – Distribution by gender, age, and class 
3)	Survival Overview – High-level survival patterns 
4)	Gender Analysis – Survival differences by gender 
5)	Class & Age Analysis – Combined impact of socio-economic status and age 
6)	Additional Factors – Secondary drivers (group size, fare anomalies, ticket patterns)
7)	Passenger Stories – Selected profiles to contextualize data insights 

KEY FINDINGS
Gender is the strongest predictor of survival, with significantly higher survival rates among female passengers. 
Passenger class plays a critical role, reflecting unequal access to safety resources. 
Age impacts survival, particularly for children and older passengers. 
Secondary factors (e.g., group size, fare anomalies) show localized influence but are less decisive. 
Due to data limitations, no reliable conclusions can be drawn regarding deck or cabin location.

TOOLS & SKILLS DEMONSTRATED
• Power BI (data modeling, DAX, interactive dashboards) 
• Data cleaning and transformation 
• Feature engineering 
• Data storytelling and UX design 
• Critical evaluation of data quality 


