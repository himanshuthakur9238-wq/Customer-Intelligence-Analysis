# Customer-Intelligence-Analysis
This project analyzes customer transaction data from the Online Retail II  dataset to better understand purchasing behavior and identify customers who  may be at risk of churning. The dataset contains detailed transaction records  including product purchases, quantity, price, and customer information across  multiple countries.The analysis was conducted in two stages. The first stage focused on 
exploratory data analysis to uncover patterns in revenue, product performance, 
and customer behavior. The second stage involved building predictive models 
to identify customers who are likely to churn based on their purchasing history. 
A customer was defined as churned if they had not made a purchase within 90 
days of the most recent transaction date in the dataset. 
The objective of this project is to generate actionable insights that can help the 
business improve customer retention and focus marketing efforts on the most 
valuable customer segments. 
2. Key Findings from Exploratory Data Analysis 
The exploratory analysis revealed several meaningful patterns in the data. 
First, the monthly revenue analysis showed that sales fluctuate significantly 
across different months. Certain periods experience strong spikes in revenue, 
likely due to seasonal demand or promotional campaigns. Understanding these 
patterns allows the business to better plan inventory, staffing, and marketing 
strategies during peak periods. 
Second, revenue distribution across countries shows that a small number of 
markets contribute the majority of sales. As expected, the United Kingdom 
accounts for the largest share of revenue since the retailer operates primarily 
in that market. However, several other countries also generate meaningful 
sales, suggesting potential opportunities for international growth. 
Third, the product-level analysis revealed that a relatively small group of 
products generates a large portion of total revenue. These high-performing 
products should be prioritized in marketing campaigns and inventory 
management because they have the greatest impact on overall sales 
performance. 
Fourth, customer behavior analysis showed that purchasing activity is highly 
uneven across the customer base. A small percentage of customers generate a 
disproportionately large share of revenue. These high-value customers 
represent the most important segment for the business, and retaining them 
should be a strategic priority. 
Finally, RFM segmentation was used to classify customers into groups such as 
Champions, Loyal Customers, At Risk, and Lost Customers. This segmentation 
helps the company understand which customers are highly engaged and which 
ones may require targeted retention strategies. 
3. Predictive Modelling for Customer Churn 
After completing the exploratory analysis, a predictive modelling approach was 
used to identify customers who are likely to churn. A customer was classified as 
churned if they had not made a purchase within the last 90 days relative to the 
most recent transaction in the dataset. 
Customer-level behavioral features such as total revenue, number of orders, 
average order value, and number of unique products purchased were used as 
input variables for the predictive models. 
Two classification models were trained and evaluated: Logistic Regression and 
Random Forest. 
Logistic Regression provides a simple and interpretable model that estimates 
the probability of customer churn based on purchasing behavior. Random 
Forest, on the other hand, is a more complex ensemble model that combines 
multiple decision trees to capture non-linear relationships in the data. 
Both models were evaluated using standard classification metrics including 
accuracy, precision, recall, and F1 score, along with ROC-AUC to measure how 
well the model distinguishes between churned and active customers. 
The results indicate that Random Forest generally performs better in 
identifying churn patterns because it can capture more complex interactions 
between customer behavior variables. However, Logistic Regression remains 
useful because it provides a clearer interpretation of how different variables 
influence churn probability.
4. Key Drivers of Customer Churn 
Feature importance analysis from the Random Forest model highlights the 
factors that most strongly influence customer churn. 
Purchase frequency and total spending emerged as the most significant 
predictors. Customers who purchase more frequently and spend larger 
amounts tend to remain active for longer periods. Conversely, customers with 
fewer purchases and lower overall spending are more likely to churn. 
Average order value also plays an important role, as customers who 
consistently make higher-value purchases appear more engaged with the 
business. The number of unique products purchased indicates how broadly 
customers interact with the product catalog, which may also reflect stronger 
customer loyalty. 
These findings suggest that declining purchasing activity can serve as an early 
warning signal for customer churn. 
5. Business Recommendations 
Based on the analysis, several recommendations can help improve customer 
First, the company should focus on retaining its highest-value customers, 
particularly those identified as Champions and Loyal Customers in the RFM 
segmentation. These customers generate a large portion of revenue and should 
be targeted with loyalty programs, personalized promotions, and exclusive 
offers. 
Second, customers identified as At Risk should be proactively re-engaged 
through targeted marketing campaigns. For example, personalized email offers 
or limited-time discounts could encourage these customers to return before 
they churn completely. 
Third, monitoring customer activity levels can help identify early signs of churn. 
If a previously active customer significantly reduces their purchasing frequency, 
the business can intervene with retention incentives before the customer 
becomes inactive. 
Finally, the company should prioritize inventory and marketing investments 
around its best-performing products and strongest geographic markets. This 
approach will maximize revenue impact while supporting continued customer 
engagement. 
6. Conclusion 
This project demonstrates how transaction data can be used to generate 
meaningful insights about customer behavior and predict potential churn. By 
combining exploratory data analysis with predictive modelling techniques, 
businesses can better understand which customers are most valuable and 
which ones may require attention. 
The findings highlight the importance of customer engagement, purchasing 
frequency, and spending behavior in determining long-term customer loyalty. 
Implementing targeted retention strategies based on these insights can help 
the company reduce churn and strengthen overall customer relationships.
