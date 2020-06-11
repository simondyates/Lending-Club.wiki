# Capstone Project
## Project proposal

### 1. Group description
### 	1.1. Group name
Deep Lending

### 	1.2. Students names, background and target industry if any
Dmitri Levonian: Finance, private equity
Robert Atuahene: Finance, risk management
Simon Yates: Finance, trading
Dan Toledano: Finance, quant

### 	1.3. Group structure: roles and responsibilities

Student	Data science	Project team
**Dmitri**	
- identifying, processing, and visualizing features known at loan issue
- focus on classification algorithms, including strategies to balance the classes
- implementing precision/recall metrics relevant for different stakeholders- project proposal submission (part 2)
- presentation (relevant features, classification models)	- project proposal submission (part 2)
- presentation (relevant features, classification models)

**Robert**	
- EDA and insights – text data
- survival time analysis
- machine learning	- project proposal submission (part 3)
- presentation
- project management

**Simon**
- data engineering – external (macro-economic features)
- machine learning
- EDA and insights	- project proposal submission (part 4)
- presentation
- time management

**Dan**
- machine learning
- Portfolio construction & optimization.	- project proposal submission (part 1)
- presentation


 
### 2. Why do we want to develop a data science project?
### 2.1 Objective: what problem do you want to solve? What questions are you trying to answer? How will you measure the success of your analysis from a business/user perspective?

### Context: 
The peer-to-peer lending companies emerged as popular unsecured lending platforms over the last 15 years. The average default rates at these platforms are significantly higher than with regular consumer credit, which hampers the P2P industry’s development as an asset class.  
The accurate assessment of the borrowers’ credit risk is therefore a central issue which determines both the platform’s profitability and loan portfolios’ risk/return profile. 

### Objective: 
- Using Lending Club historical data, to assess the probabilities of borrowers’ full repayment vs settlement vs default based on the data available at the time of disbursement.
- Based on this risk assessment, we will pursue dual objectives: 
•	to provide actionable recommendations for the platform to improve the applicants mix and its own profitability
•	to provide tools for the investors to build portfolios with better risk/return profiles than the current default ones

### Measure of success:
- improvement of precision of approving performing loan applications
- improvement of ROI for certain portfolios for the investor in Lending Club

### 2.2. Scope of application: what population and timeframe will your analysis/model be applied to or used for? 

### Population: 
The analysis will be relevant for: 
•	customer risk assessment process at Lending Club and potentially other unsecured lending platforms,
•	individual investors aiming to improve the performance of existing loan portfolios 

### Timeframe: 
The Lending Club data covers its entire history up to 2018. This provides enough context to explore general patterns and build improved portfolios.

However, in the post-COVID era, the behavior of borrowers and lenders may change quite significantly. To what extent our findings are relevant to today’s loan applications and existing portfolios, can only be explored if we obtain most recent Lending Club data. 
 
### 3. How do you translate the objective and scope in terms of data?
### 3.1. What dataset(s) do you plan to use? Initial description: source, granularity, number of observations, variables list…
**Dataset 1:** accepted applications data
•	Source: Lending club, approved loan requests
•	Request level data
•	~11yrs of data: 2007 – Q42018 ->2.26m records, 151 columns
•	Target: Loan_status, Other variables of interest: int_rate, term, fico_score, dti, mort_acc, annual_inc_grade, loan_amount, home_ownership
•	Features: limit variables to features known to potential investors at loan request time. 
**Dataset 2:** rejected applications data
•	Source: Lending club, rejected loan requests
•	Request level data
•	~11yrs of data: 2007 – Q42018 ->20mm records, 9 columns
•	Features of interest: Amount requested, Application date, Loan_title, Risk_score, dti, Employment_length
**Dataset 3:** Macro-economic data – US Interest Rates, Credit Spreads, non-farm payrolls/unemployment rate
•	Source: external – Bloomberg, BLS, FRED
•	Prevailing spreads at the time of loan request and over duration of loans
•	Spans duration of dataset: 2007 – Q42018
•	Curves of interest: 3m US Libor vs Fed-fund rates, 2yr-10yr spread, 5-yr CDS curves
### 3.2. What data treatment and analysis do you plan? Data Aggregation, target variable definition, tools, analysis/machine learning, ...  
**Data preparation**
•	remove features not available to investors at loan request data
•	merge external dataset (Dataset 3 to Dataset 1) by loan request date
•	transform numerical data
•	text feature processing – employment_title, loan_purpose, desc 

**Target variable**
- Loan status at various intervals since loan origination

**Optimal Portfolio Selection**
- Define risk vs. reward criteria. Risk metric: Expected Shortfall or max drawdown.
- Multiple portfolio simulations evaluated by Risk metric comparing portfolios selected using our predictive model vs. Lending Club’s loan grades

**Tools**
- Python: Data preparation, EDA, modelling

**Analysis**
- EDA: univariate and bivariate analyses, correlations and visualizations 
- Supervised: baseline model->Logistic regression classifier. Advanced classifiers: XGBoost, ANN
- Unsupervised: Explore clustering techniques if time permits
 
### 4. Project plan

**Phase 1**
•	Hold project kick-off meeting
•	Analyst Lending Club’s business model and strategy.  Identify precise questions of interest
•	Understand the dataset: available features and degree of missingness
•	Identify other datasets that may be predictive (e.g. macroeconomic indicators such as unemployment rate, credit spreads, short-term interest rates)
•	Perform data analysis to understand the linkage between the interest-rate charged on a loan and borrowers credit ratings
•	Perform data analysis to understand the drivers of early termination (both prepayment and default)
•	Specify precisely what modelling will occur in phase 2
•	Stretch goal: train a ‘proof of concept’ simple model

**Milestone 1:** completed EDA with precise goals detailed for Phase 2.

**Phase 2**
•	Train a logistic regression model to predict loan status at a given horizon
•	Test the model on out-of-sample data and interpret the results
•	Define a metric for portfolio risk to be used in portfolio construction
•	Combine this metric with the predictive model to construct most efficient portfolios
•	Evaluate other models for predicting loan status (gradient boosting, neural nets)
•	Collate all results and draw summary conclusions
•	Prepare final presentation

**Milestone 2:** multiple trained models and clear conclusions summarized in a presentation
•	2 day buffer period to hone presentation / perform additional analysis

 ![](https://github.com/simondyates/Lending-Club/blob/master/project_plan.png)

