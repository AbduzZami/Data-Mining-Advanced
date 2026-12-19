# Data Mining and Warehousing — Note

Dec 17, 2026 · Abduz Zami · CSE 6310, RUET

## How to read this note

The note follows Part 1 slides 1–117 (chapters 1–14) and Part 2 slides 1–115 (chapters 15–23) in order; every chapter title gives its slide numbers. Each chapter ends with a "Remember" line for quick revision, and a "Common questions answered" section covers the questions that usually come up while reading. The glossary at the very end defines every technical term.

## Chapter 1: Introduction to Data Mining (slides 1–16)

Data mining means finding patterns in large amounts of data that nobody knew before and that can be put to use. Simply fetching data (retrieval) is not data mining.

### 1.1 Course materials (slides 1–2)

Course: CSE 6310, teacher Dr. Julia Rahman, Professor, Department of CSE, RUET. Main textbook: *Data Mining: Concepts and Techniques* by Jiawei Han, Micheline Kamber and Jian Pei, along with the slides and online resources.

### 1.2 Data is everywhere, and where it comes from (slides 4–5)

Almost every activity now produces data: computer simulations, social networks like Twitter, sensor networks, road traffic, cyber-security logs, e-commerce.

| Kind of source | Examples | Real example |
| --- | --- | --- |
| Organizational | Purchase transactions, bank and fraud logs, website/app usage, customer service | Every bill at Shwapno supershop; bKash transaction logs |
| Scientific | Environmental sensors, genome measurements, images and remote sensing, simulation output | Weather office sensors; satellite images; MRI scans |

Always ask three questions about any source:

- **Quality:** how accurate and complete is the data? A broken sensor reports wrong temperatures.
- **Provenance:** who collected it, when and how? Without knowing, you cannot trust the results.
- **Representativeness:** does the sample look like the whole population? Data from Dhaka's online shoppers cannot describe shoppers across the whole country.

### 1.3 What can we do with data? (slides 6–8)

The slides give three situations, each asking the same question: what knowledge can we extract from so much data?

1. **A supermarket owner with millions of market baskets (the list of items bought together on one bill):**
   - *Product placement:* keep items that sell together near each other (bread and butter).
   - *Catalog creation:* decide which products to advertise together.
   - *Recommendation:* for an online store, show "people who bought this also bought that" (Daraz/Amazon).
2. **A search engine with toolbar logs (pages viewed, searches, clicks, ad clicks, with user id and time):**
   - *Ad click prediction:* predict which user will click which ad, so the right ad is shown.
   - *Query reformulation:* learn how people change their searches. Someone types "cheap flight", finds nothing useful and then types "Dhaka to Cox's Bazar flight price"; the engine learns what the first query really meant.
3. **A biologist with microarray data (expression values of thousands of genes in thousands of tissues):** the data is a huge table, rows = genes, columns = tissues. The goal is to find **groups of genes and tissues**, i.e. which genes are active together in which tissues. That is a clustering task.

### 1.4 Data representations (slide 9)

| Type | Example | Watch out for | Simple explanation |
| --- | --- | --- | --- |
| Numeric | Temperature, income | Scaling and outliers | Income runs from 10 thousand to 10 lakh, age from 18 to 60; without matching scales the bigger numbers dominate. An outlier is an unusual value (someone earning 10 crore). |
| Categorical | Department, product type | Encoding and rare categories | Computers do not understand words, so "CSE/EEE" must be turned into numbers (one-hot encoding). Very rare categories are hard to learn from. |
| Set / transaction | {Bread, Milk} | Item co-occurrence | The key question is which items appear together. |
| Sequence / time series | Hourly sensor readings | Order and time dependence | Today's value depends on yesterday's, so the order must not be shuffled. |
| Graph | Social network connections | Structure and connectivity | Who is linked to whom, which node is central. |

### 1.5 Retrieval vs discovery (slide 10)

| Database retrieval | Data mining (discovery) |
| --- | --- |
| Fetch customer 472's purchases | Group customers by behaviour |
| Count the orders in October | Detect unusual transaction patterns |
| List users whose login failed | Predict future purchases from attributes |

The key difference: in retrieval you already know what you are looking for, and the answer sits directly in the database. In mining you do not know what you will find; the pattern is hidden in the data. Finding a particular book in a library is retrieval; finding a pattern in readers' habits is mining. Not every SQL query is mining, but analysis needs both.

### 1.6 Origins and need (slides 11–12)

Classical statistical methods often fail on today's data because it is:

- **Large-scale:** millions of records that do not fit in ordinary memory.
- **High dimensional:** thousands of attributes per record (e.g. gene data).
- **Heterogeneous:** many kinds of data together (numbers, text, images).
- **Complex:** complicated structures such as graphs, sequences, video.
- **Distributed:** spread across many servers or cities.

So data mining grew out of the meeting of three fields, statistics, machine learning and databases, and is now a core part of data science.

**Why we need it:** raw data says nothing by itself; knowledge has to be extracted by analysis, and computers do this far faster than people. Often **more data helps more than a cleverer algorithm**. Google solved many natural language processing problems (such as translation) mainly by looking at huge amounts of text. AlphaFold learned from thousands of known protein structures to predict the 3D shape of new proteins.

### 1.7 Definitions (slides 13–14)

**Data mining** is the process of discovering patterns, trends and actionable insights from large amounts of data, combining techniques from statistics, machine learning and database systems. The essence: finding knowledge that is new, non-obvious, useful and previously unknown.

Another definition: analysing large databases **semi-automatically** (people give direction, the computer does the heavy work) to find patterns that are:

| Quality | Meaning | Example: "people who buy chips on Thursday night also buy soft drinks" |
| --- | --- | --- |
| Valid | Holds on new data with some certainty | The rule still holds in next month's bills |
| Novel | Not obvious, not known before | "People buy rice" is nothing new; the Thursday link is |
| Useful | You can act on it | Offer a combo deal on the two on Thursdays |
| Understandable | People can interpret it | The rule fits in one line |

### 1.8 Data mining in business intelligence (slide 15)

![Data mining sits between raw data and decisions](images/01-bi-pyramid.png)

*Data mining sits between raw data and decisions (layers of business intelligence · data at the bottom, decisions at the top)*

The bottom layer is raw data (paper, files, web, databases). The DBA cleans it and stores it in a warehouse. The data analyst first looks at summaries and reports, then mines for hidden patterns. The business analyst presents them in charts, and the end user (a manager) decides. The higher you go, the less data but the more decision-ready the knowledge.

### 1.9 A multi-dimensional view of data mining (slide 16)

Any data mining task can be described by four questions:

| Dimension | Question | Examples |
| --- | --- | --- |
| Data to be mined | Which data? | Relational DB, data warehouse, transactions, time series, text and web, multimedia, graph/social network |
| Knowledge to be mined | What kind of knowledge? | Characterization, discrimination, association, classification, clustering, outlier analysis |
| Techniques utilized | Which techniques? | Machine learning, statistics, pattern recognition, visualization, high-performance computing |
| Applications adapted | Where is it used? | Retail, telecom, banking, fraud analysis, bio-data, stock market, text and web mining |

New terms:

- **Characterization:** a summary of the general features of one class. E.g. "people who spend over 1 lakh taka a year are usually 30–45 years old and urban".
- **Discrimination:** a comparison of two classes. E.g. how regular customers differ from one-time customers.
- **Descriptive vs predictive:** descriptive mining describes properties of the current data; predictive mining estimates future or unknown values (chapter 3).

### 1.10 Common questions answered

**Question: Are data mining and machine learning the same thing?**

No. Machine learning is the set of algorithms that learn from data, such as decision trees or neural networks. Data mining is the whole job of extracting knowledge from large data; ML algorithms are one tool in it, alongside databases (fetching huge data quickly) and statistics (checking whether results are real).

**Question: How is data mining different from statistics?**

Statistics usually tests a hypothesis fixed in advance, such as "does a new fertiliser raise yield?", on a relatively small sample. Data mining searches huge data for unknown patterns without a prior hypothesis, then uses statistics to check them.

**Question: Why is counting "orders in October" not mining? It also extracts information from data.**

Because the question is known in advance and the answer is just a count; no hidden relationship comes out of the data. In mining the question is open, such as "what kinds of customers are there?", and nobody knew the answer before.

**Question: Why "semi-automatically" in the definition, not fully automatic?**

People decide which data to use, what to ask and which results are acceptable. The computer does the calculation over thousands of records. So the work is half human, half machine.

**Question: What happens if one of the four qualities is missing? Give an example.**

"People whose names start with A buy more on Tuesdays" may be novel, but it is not useful (nothing to act on) and probably not valid either (a one-off coincidence). The millions of numbers inside a complex neural network may be valid but are not understandable. Only when all four qualities hold can a pattern be called knowledge.

**Question: What does high dimensional mean, and why is it a problem?**

Dimension is the number of columns or attributes in each record. With values for 1,000 genes the data is 1,000-dimensional. When dimensions are very many, almost all points seem about equally far apart, so distance-based methods (such as clustering) weaken. This is the **curse of dimensionality**.

**Question: Why the AlphaFold example here?**

AlphaFold is an AI model that predicts a protein's three-dimensional structure from its amino-acid sequence. It learned from thousands of previously known protein structures, so it is a real proof of the idea "new knowledge from huge data".

**Question: Are characterization and classification the same?**

No. Characterization describes the features of a class ("what are regular customers like?") and predicts nothing. Classification predicts whether a new customer will become regular.

**Remember:** data mining = discovering unknown, valid, novel, useful and understandable patterns; it is not retrieval.

## Chapter 2: The KDD process (slides 17–20)

KDD (Knowledge Discovery in Databases) is the whole journey from question to evidence; data mining is only one central step in it.

### 2.1 Data mining vs KDD (slide 17)

- **KDD** = the whole process from start to end: selecting, cleaning and transforming data, mining, evaluating and interpreting.
- **Data mining** = the middle step, where algorithms run and patterns come out.
- Selection, cleaning, transformation, evaluation and interpretation are just as important. Feed dirty data and even the best algorithm gives wrong results (garbage in, garbage out).
- The process is **iterative**: after seeing a result you may have to go back, rebuild the data or change the model.

**Analogy:** a gold mine. Choosing where to dig, digging up the soil, washing, melting and testing the purity together make up KDD. The moment the gold grains are separated from the soil is data mining.

### 2.2 Steps of KDD (slides 18–19)

![KDD: from raw data to knowledge, going back a step when needed](images/02-kdd-process.png)

*KDD: from raw data to knowledge, going back a step when needed (the KDD process · 5 steps, iterative)*

The picture shows Fayyad's five-step model. Each arrow is an action and each box is that action's result. Dashed arrows show that you can return to an earlier step from any stage.

| Step | What is done | Example (student data) |
| --- | --- | --- |
| 1. Selection | Choose data relevant to the question | Take only students admitted in 2024 |
| 2. Preprocessing | Fix errors, blanks and duplicates | Remove a student entered twice; fill missing marks |
| 3. Transformation | Bring data into a form the algorithm can use | Convert days present into a percentage; normalization |
| 4. Data mining | Run algorithms to find patterns | Classification to predict who may fail |
| 5. Interpretation / Evaluation | Check whether patterns are really useful, and present them | Test the model on a new semester's data, write a report |

The Han–Kamber textbook describes the same process in seven steps (this also comes in exams):

1. **Data cleaning:** remove noise and inconsistent data.
2. **Data integration:** combine data from several sources.
3. **Data selection:** choose the data relevant to the analysis.
4. **Data transformation:** summarise or aggregate to make data fit for mining.
5. **Data mining:** extract patterns with intelligent methods.
6. **Pattern evaluation:** identify the truly interesting patterns with interestingness measures.
7. **Knowledge presentation:** show results to users with visualization.

The first four steps together are called **data preprocessing**.

### 2.3 Example: from question to evidence (slide 20)

**Situation:** a university wants to know which student support activities (tutorials, mentoring, library use) are associated with completing a course.

1. **Fix the question and cohort:** write a clear question and decide whom to analyse (the cohort). E.g. "first-year students in 2024 enrolled in at least one course."
2. **Select and check the records:**
   - *Missingness:* which cells are empty? What do we do with students who have no attendance data?
   - *Duplicates:* is any student listed twice?
   - *Consent:* is there permission to analyse students' data (privacy and ethics)?
3. **Transform and analyse:** transform the inputs (e.g. count tutorial visits), then run descriptive analysis (which activities appear together) or predictive analysis (who will finish the course).
4. **Conclusion:** check the pattern on suitable data (e.g. another semester) and report the limitations.

An example limitation: "students who attend tutorials pass more" does not mean tutorials cause passing. Perhaps hard-working students are the ones who attend. **Association is not causation.**

### 2.4 Common questions answered

**Question: In the exam, do I write Fayyad's 5 steps or Han's 7 steps?**

Whichever the question asks. If it does not say, write Han's 7 steps and show how they match:

| Fayyad (5 steps) | Han–Kamber (7 steps) |
| --- | --- |
| Selection | Data selection |
| Preprocessing | Data cleaning + data integration |
| Transformation | Data transformation |
| Data mining | Data mining |
| Interpretation / Evaluation | Pattern evaluation + knowledge presentation |

**Question: What exactly does data integration involve?**

Matching data from several sources into one table. E.g. joining the admission office's student list with the exam controller's results by student ID. Problems arise when one source says "Student\_ID" and the other "Roll", or when the same student's name is spelled two ways.

**Question: What do I do with missing values?**

Three common options: drop rows with blanks (if there are few), fill in the mean or the most frequent value, or keep a separate value called "unknown". First think about why values are missing: if only weak students' attendance was not recorded, dropping them biases the result.

**Question: Give a real example of the "iterative" process.**

Mining showed that every failing student had 0% attendance. Checking revealed that one section's attendance was never entered into the database. So we go back to the preprocessing step, fix that data and mine again.

**Question: Why check consent?**

A student's grades and attendance are personal information. Analysing them without permission is unethical and illegal in many countries. So you check the purpose for which the data was collected and whether the analysis falls within it.

**Question: How do I prove the difference between association and causation?**

Association says two things happen together; causation says one makes the other happen. Proving cause needs a controlled experiment, such as giving tutorials to a randomly chosen half of the students and not to the other half, then comparing. Old data alone cannot show cause.

**Remember:** KDD = Selection → Preprocessing → Transformation → Data Mining → Interpretation/Evaluation, and it does not finish in one pass; it loops.
## Chapter 3: Predictive vs Descriptive, Regression (slides 21–25)

Data mining tasks fall into two groups: predictive (estimating unknown values) and descriptive (describing the structure inside the data).

### 3.1 Two big goals (slides 21, 23)

![Two goals, six core tasks](images/03-mining-tasks.png)

*Two goals, six core tasks (data mining tasks · predictive and descriptive)*

| Task | What it does | Simple example |
| --- | --- | --- |
| Classification | Predicts a category | Is an email spam or not |
| Regression | Predicts a number | How many lakh taka a house costs |
| Forecasting | Predicts future observations | Tomorrow's temperature |
| Clustering | Finds groups without labels | Customer groups by shopping style |
| Association rules | What happens together | {Milk} → {Bread} |
| Anomaly detection | Flags unusual cases | A sudden 1-lakh-taka card transaction at midnight |

Some methods serve both goals (e.g. cluster first, then predict using those groups). Rule: choose the task from the question, not from the algorithm.

The same data table can answer four kinds of questions: predictive modeling (estimate a new record's value), clustering (groups of similar records), association rules (e.g. what else people buy with milk), and anomaly detection (unusual records that differ from the rest).

### 3.2 Exercise answer: which task? (slide 22)

A university has grades, course enrollment, attendance and course feedback.

1. **Will a student pass?** → **Classification** (two categories, Pass/Fail, and past students' labels are known).
2. **Group courses by enrollment pattern** → **Clustering** (no group names are given in advance).
3. **Find unusual enrollment activity** → **Anomaly detection** (e.g. one student enrolled in 18 courses in one semester).

### 3.3 Regression and forecasting (slide 24)

**Regression** predicts a continuous outcome (Y) from some explanatory variables (X). The simplest form is a straight line:

![y = w_0 + w_1 x](images/formula-01.png)

E.g. x = advertising spend (lakh taka), y = sales. If the model learns w0 = 20 and w1 = 5, then for 2 lakh taka of advertising the predicted sales = 20 + 5 × 2 = 30 lakh taka.

In forecasting, three things must be fixed first:

- **Prediction horizon:** how far ahead to predict (tomorrow, or next month).
- **Sampling rate:** how often data arrives (hourly, daily).
- **Feature availability:** what information is really in hand at prediction time. Tomorrow's humidity is not known today, so it cannot be a feature.

Examples on the slide: sales of a new product from advertising spend; wind speed from temperature, humidity and air pressure; time-series prediction of a stock market index. Regression has long been studied in statistics and neural networks.

### 3.4 Designing a proper test (slide 25)

**Situation:** a model predicts tomorrow's value from yesterday's sensor readings.

1. **Is random row splitting right?** No. A random split puts future days in training and past days in test. The model "sees the future" (future leakage), so results look artificially good. Neighbouring days also have almost the same values, which makes the test easy. Solution: a **chronological split**, e.g. train on January–October, test on November–December.
2. **Where are normalization parameters computed?** Only on the training data (mean, std or min, max). Taking them from all the data lets test information leak into training.
3. **Which baseline?** The **naive persistence forecast**: "tomorrow's value = today's value". If the baseline's mean error (MAE) is 2.0°C and the model's is 1.8°C, the model is only 10% better. Without a baseline, "error 1.8" tells you nothing about whether that is good or bad.

### 3.5 Common questions answered

**Question: How do I tell whether a problem is classification or regression?**

Look at the output. If the answer is one of a few named values (Pass/Fail, spam/not spam, grade A/B/C), it is classification. If the answer can be any number (price, temperature, marks of 73.5), it is regression. "Will it rain tomorrow?" is classification; "how many millimetres will it rain tomorrow?" is regression.

**Question: Is forecasting something separate, or regression?**

Forecasting is a kind of regression whose inputs are past values (yesterday's and the day before's sales) and whose output is a future value. The difference is that time order must be kept, so the train/test split is also by time.

**Question: Why is anomaly detection descriptive when it predicts fraud?**

Anomaly detection usually has no labels; the algorithm only looks for records very different from the rest. So it is descriptive. If past transactions are labelled "fraud" or "legit" and the model learns from them, it becomes classification.

**Question: What is normalization, and how is it done?**

Bringing numbers on different scales into the same range, so attributes with large numbers do not control the result alone. The simplest method is min-max: new value = (x − min) / (max − min), which puts all values between 0 and 1. E.g. with ages from 18 to 60, 39 becomes (39 − 18) / (60 − 18) = 0.5.

**Question: Why normalize with training data only?**

Test data stands for "the future", which should not be known while building the model. Taking min and max over all the data leaks test information into training. Test data must be transformed using the training min and max.

**Question: What is data leakage?**

The model seeing information that will not be available at real prediction time. The model then looks great in testing but performs badly in reality. E.g. keeping a "number of court cases" column when predicting loan default, a column that is only created after someone defaults.

**Question: Why do we need a baseline?**

A baseline is the simplest possible rule, such as "tomorrow's value = today's value" (persistence forecast) or "call everyone the most common class". If a complex model does not beat the baseline, it is not worth building.

**Remember:** keep time order in time-based data, normalize with training data only, and always compare against a baseline.

## Chapter 4: Classification (slides 26–29)

Classification is the process of learning which of a set of predefined classes (such as Yes/No) a new record falls into.

### 4.1 Definition and steps (slide 26)

- We have a set of records, called the **training set**.
- Each record has some attributes; one of them is the **class** (what we want to predict).
- Goal: find a **model** for the class as a function of the other attributes' values.
- Purpose: assign the correct class as accurately as possible even to records never seen before (unseen records).
- A **test set** is needed to measure how good the model is. Data is usually split in two (e.g. 80% training, 20% test).

![Learn with the training set, check with the test set](images/04-classification.png)

*Learn with the training set, check with the test set (classification steps · learn and check)*

The first step is **induction**: the algorithm builds a model from the training set. The second is **deduction**: the model is applied to the test set to measure accuracy, and then used on new records. Keeping the two sets separate is essential; otherwise the model memorises (overfitting) and we wrongly think it is good.

### 4.2 Example: who will cheat on taxes? (slides 27–28)

The slide's table has column labels categorical, categorical, quantitative, class. So Refund and Marital Status are categories, Taxable Income is a number and Cheat is the class.

**Training set:**

| Tid | Refund | Marital Status | Taxable Income | Cheat (class) |
| --- | --- | --- | --- | --- |
| 1 | Yes | Single | 125K | No |
| 2 | No | Married | 100K | No |
| 3 | No | Single | 70K | No |
| 4 | Yes | Married | 120K | No |
| 5 | No | Divorced | 95K | Yes |
| 6 | No | Married | 60K | No |
| 7 | Yes | Divorced | 220K | No |
| 8 | No | Single | 85K | Yes |
| 9 | No | Married | 75K | No |
| 10 | No | Single | 90K | Yes |

From this data an algorithm can learn a model (a decision tree) like this:

1. If Refund = Yes → Cheat = No.
2. Otherwise, if Married → Cheat = No.
3. Otherwise (Single/Divorced), if Income > 80K → Cheat = Yes, else No.

Check: record 5 (No, Divorced, 95K) → Yes by rule 3, and the table says Yes. Record 3 (No, Single, 70K) → No, and the table says No. Now for a new test record (No, Single, 75K, ?) the model says Cheat = No.

The "credit worthiness" example on slide 27 is similar: from income, age and past loan history, a bank decides whether a customer deserves a loan (Good) or not (Bad). Good/Bad is the class here.

### 4.3 Classification vs regression (slide 29)

| Aspect | Classification | Regression |
| --- | --- | --- |
| Output | Discrete label (separate values) | Continuous number |
| Example | Transaction is fraud / not fraud | How many taka the transaction is |
| Metrics | Precision, recall, F1 | MAE, RMSE |

Two regression metrics:

![\text{MAE} = \frac{1}{n}\sum_{i=1}^{n} |y_i - \hat{y}_i| \qquad \text{RMSE} = \sqrt{\frac{1}{n}\sum_{i=1}^{n} (y_i - \hat{y}_i)^2}](images/formula-02.png)

Example: actual values 100 and 200, predictions 110 and 180. Errors are 10 and 20. MAE = (10 + 20) / 2 = 15. RMSE = √((100 + 400) / 2) = √250 ≈ 15.8. RMSE punishes large errors more because errors are squared. Precision, recall and F1 are covered with examples in chapter 7.

Both need a trustworthy validation design (a proper train/test split) and a baseline.

### 4.4 Common questions answered

**Question: What does a "model" actually look like?**

A model is a rule or formula that turns input attributes into a class. It can be a decision tree (a tree of questions, like the three-step rule above), a set of if-then rules, or a mathematical formula. When a new record arrives, the model runs it through those rules and gives the answer.

**Question: How does a decision tree decide which question to ask first?**

The attribute that separates Yes and No most cleanly comes first. The measure of "how clean" is **information gain**: the difference between how mixed the data was before the split (entropy) and how much that dropped after it. In the example, Refund = Yes alone gives all No, so starting with Refund pays off.

**Question: What is overfitting, and how can I tell?**

When a model memorises the training data, even its errors and coincidences, it does badly on new data. It is like a student who memorises last year's answers and cannot handle new questions. Sign: very high training accuracy (e.g. 99%) but much lower test accuracy (e.g. 65%).

**Question: How much of the data goes into the test set?**

Common splits are 70/30 or 80/20. With little data, **cross-validation** is used: split the data into k parts (e.g. 5), use one part as test each time and the rest as training; the average accuracy over the 5 runs is the final result.

**Question: What is the difference between categorical and quantitative attributes?**

Categorical values are a few names (Refund: Yes/No; Marital Status: Single/Married/Divorced); you cannot add or subtract them. Quantitative values are numbers (Taxable Income: 70K, 125K); you can compare them (> 80K) and take averages.

**Question: What does credit worthiness mean?**

How trustworthy a customer is to repay a loan. A bank trains a model on past customers' information (income, job, loan repayment history) and outcomes (repaid / did not repay), then places each new applicant in the Good or Bad class.

**Remember:** classification = learning from labelled data to name the category of new records; training and test sets are kept separate.

## Chapter 5: Collaborative Filtering and Clustering (slides 30–34)

Collaborative filtering predicts your preferences from other people's (predictive); clustering finds groups of similar records without labels (descriptive).

### 5.1 Collaborative filtering (slides 30–31)

Predicting a new user's preferences from a database of users' preferences. Whether you will like a new movie is judged from three things:

- your past preferences,
- people whose past preferences are like yours,
- their ratings of the new movie.

Netflix or YouTube recommendations, an online bookshop's "recommended for you", or attracting buyers with discounts are all examples.

**Example (ratings 1–5):** how much will Rahim like Movie D?

| User | Movie A | Movie B | Movie C | Movie D |
| --- | --- | --- | --- | --- |
| Rahim | 5 | 4 | 1 | ? |
| Karim | 5 | 5 | 1 | 2 |
| Joy | 4 | 4 | 2 | 1 |
| Sumi | 1 | 2 | 5 | 5 |

Two methods on the slide:

1. **Average vote along columns:** the average of Movie D's column = (2 + 1 + 5) / 3 ≈ 2.67. Problem: it gives everyone the same prediction and ignores personal taste.
2. **Weighted vote by similarity (GroupLens):** on A, B and C, Rahim's ratings are close to Karim's and Joy's and opposite to Sumi's. Suppose the similarity weights are Karim 0.9, Joy 0.8, Sumi 0.1. Then the prediction = (0.9×2 + 0.8×1 + 0.1×5) / (0.9 + 0.8 + 0.1) = 3.1 / 1.8 ≈ 1.7. Movie D will not be recommended to Rahim.

### 5.2 Cluster analysis (slides 32–33)

Clustering is an automatic process that puts records with close attribute values into one group. Groups are usually disjoint (each record in only one group). Two conditions:

- Points in the same cluster are more similar to each other (**minimize intra-cluster distance**).
- Points in different clusters are less similar (**maximize inter-cluster distance**).

![A good cluster: tight inside, far from the others](images/05-clustering.png)

*A good cluster: tight inside, far from the others (cluster analysis · small intra-cluster, large inter-cluster)*

Measuring "how similar" needs a similarity measure. For numeric (continuous) attributes, Euclidean distance is usual:

![d(p, q) = \sqrt{(p_1 - q_1)^2 + (p_2 - q_2)^2 + \dots + (p_n - q_n)^2}](images/formula-03.png)

Example: for p = (2, 3) and q = (5, 7), d = √(3² + 4²) = √25 = 5. Smaller distance means more similar. Other measures are used depending on the problem (e.g. cosine similarity for text).

Real example: a mobile operator clustered customers by monthly talk minutes and data use and found three groups: "talks a lot, little data", "talks little, lots of data" and "low on both". A separate package can be designed for each group.

### 5.3 Clustering vs classification (slide 34)

| Aspect | Classification | Clustering |
| --- | --- | --- |
| Labels | Needs known labels in training (supervised) | Needs no labels (unsupervised) |
| Goal | Give new records the right label (generalize) | Find meaningful structure in the data |
| Checking | Train/test performance | Robustness (same result on repeated runs) and interpretability (whether people can make sense of it) |

Caution: the groups clustering produces are not always "real" categories. Ask an algorithm for 3 groups and it gives 3, whether or not the data really has 3.

### 5.4 Common questions answered

**Question: How does collaborative filtering measure how well two people's tastes match?**

It looks at the movies both have seen and checks how far their ratings move in the same direction. Common measures are correlation or cosine similarity; a value near 1 means a strong match, 0 means no relation, and a negative value means opposite tastes. In the example Rahim (5, 4, 1) and Karim (5, 5, 1) are nearly the same, so similarity is high; Sumi (1, 2, 5) is the opposite.

**Question: What about a new user with no ratings?**

This is the **cold start** problem: there are no ratings to compare, so collaborative filtering does not work. The most popular items are shown instead, or the user is asked for a few preferences at the start.

**Question: Who decides how many clusters there will be?**

In k-means the user gives k (the number of clusters). To choose a good k, run several k values and compare the **silhouette score**: it lies between −1 and 1, and near 1 means each point is tight in its own cluster and far from the others. Some algorithms such as DBSCAN find the number of clusters themselves.

**Question: How does k-means work?**

1. Place k centres (centroids) at random positions.
2. Assign every point to the group of its nearest centre.
3. Take the average of each group's points as its new centre.
4. Repeat steps 2 and 3 until the centres stop moving.

**Question: Why is Euclidean distance only for continuous attributes?**

Because it subtracts: (p − q)². "Married − Single" has no meaning. For categorical attributes we check whether values match: distance 0 if the same, 1 if different.

**Question: What is the problem when income and age are used together?**

Income differs by thousands (20,000 vs 50,000), age by decades (25 vs 35). In Euclidean distance income decides almost the whole distance and age is lost. So before clustering, normalization brings all attributes into the same range.

**Remember:** classification = supervised (labels exist), clustering = unsupervised (no labels); a good cluster = small intra, large inter distance.
## Chapter 6: Frequent Itemsets and Association Rules (slides 35–37)

Association rule mining finds which items often occur together and turns that into rules of the form "if X is present, Y will be too".

### 6.1 Core idea (slide 35)

Each record (transaction) is a set of items. Two jobs:

1. Find the item sets that often appear together (**frequent itemsets**).
2. From them, build **dependency rules** that predict the presence of some items from the presence of others.

**Market basket example:**

| TID | Items bought |
| --- | --- |
| 1 | Bread, Milk |
| 2 | Bread, Diaper, Beer, Eggs |
| 3 | Milk, Diaper, Beer, Coke |
| 4 | Bread, Milk, Diaper, Beer |
| 5 | Bread, Milk, Diaper, Coke |

Itemsets found on the slide: {Milk, Coke}, {Diaper, Milk}. Rules found: {Milk} → {Coke}, {Diaper, Milk} → {Beer}.

### 6.2 Definitions (slides 36–37)

- **Itemset:** a set of one or more items, e.g. {Milk, Bread, Diaper}. With k items it is a **k-itemset**.
- **Support count (σ):** how many transactions contain the itemset. σ({Milk, Bread, Diaper}) = 2 (TID 4 and 5).
- **Support (s):** the fraction of all transactions containing the itemset. s({Milk, Bread, Diaper}) = 2/5 = 0.4.
- **Frequent itemset:** one whose support is at least a threshold (**minsup**).
- **Association rule:** a rule X → Y, where X and Y are itemsets with no item in common.

Two key formulas measure a rule's quality:

![s(X \rightarrow Y) = \frac{\sigma(X \cup Y)}{N} \qquad c(X \rightarrow Y) = \frac{\sigma(X \cup Y)}{\sigma(X)}](images/formula-04.png)

- **Support** says how often the rule occurs (N = total transactions).
- **Confidence** says how often Y was bought when X was bought, i.e. how reliable the rule is.

**Worked example: {Milk, Diaper} → {Beer}**

1. σ(Milk, Diaper, Beer) = 2 (TID 3, 4).
2. Support = 2/5 = **0.4** (all three appear on 40% of bills).
3. σ(Milk, Diaper) = 3 (TID 3, 4, 5).
4. Confidence = 2/3 ≈ **0.67** (67% of those who bought milk and diapers also bought beer).

**Another: {Milk} → {Coke}:** σ(Milk, Coke) = 2, so support = 0.4; σ(Milk) = 4, so confidence = 2/4 = 0.5.

**Lift** (needed in chapters 7 and 12): how many times more often Y is bought when X is present than Y is bought anyway.

![\text{lift}(X \rightarrow Y) = \frac{c(X \rightarrow Y)}{s(Y)}](images/formula-05.png)

{Milk, Diaper} → {Beer}: s(Beer) = 3/5 = 0.6, lift = 0.67 / 0.6 ≈ 1.11. Lift > 1 means X and Y boost each other, = 1 means no relation, < 1 means when one is present the other comes less.

### 6.3 Two steps to find rules

1. **Frequent itemset generation:** find all itemsets with support ≥ minsup (e.g. with the Apriori or FP-Growth algorithm).
2. **Rule generation:** split each frequent itemset into rules and keep those with confidence ≥ minconf.

Keep in mind: a rule is not a cause. Buying diapers does not cause buying beer; perhaps fathers buy both in the evening.

### 6.4 Common questions answered

**Question: If we have confidence, why do we also need support?**

A rule can have 100% confidence but have happened on only one bill, i.e. by coincidence. Support shows how common the rule is. Only when both are high enough is the rule trustworthy.

**Question: Why do we need lift when 67% confidence is already high?**

Beer is on 60% of bills anyway. So after buying milk and diapers the chance of beer rose from 60% to 67%, a small increase (1.11 times). Without lift we would think the relationship was strong. If the confidence had been below beer's own support, lift would drop below one, meaning buying milk and diapers actually lowers the chance of buying beer.

**Question: Are X → Y and Y → X the same rule?**

The support is the same, but the confidence differs. {Milk} → {Coke}: milk is on 4 bills, coke on 2 of them, so confidence 2/4 = 0.5. {Coke} → {Milk}: coke is on 2 bills, milk on both, so confidence 2/2 = 1.0.

**Question: Who sets minsup and minconf, and what values should I use?**

The analyst sets them. High values give fewer but stronger rules; low values give thousands of weak rules. Usually several values are tried to see which gives a workable number of rules.

**Question: What is the key trick of the Apriori algorithm?**

If an itemset is not frequent, no larger set containing it can be frequent. E.g. {Eggs} is on only one bill, so there is no need to look at {Eggs, Milk} or {Eggs, Bread, Beer}. Pruning millions of possible sets this way speeds up the search. Step by step: first the frequent 1-item sets, from them the 2-item sets, then 3-item sets, and so on.

**Question: What is FP-Growth?**

Another algorithm, which arranges all transactions into a compact tree (FP-tree) and finds frequent itemsets without generating candidate sets. On large data it is usually faster than Apriori.

**Remember:** Support = σ(X∪Y)/N, Confidence = σ(X∪Y)/σ(X), Lift = Confidence/s(Y).

## Chapter 7: Evaluation, Confusion Matrix and Challenges (slides 38–41)

Which yardstick judges a result depends on the kind of task; a single number (such as accuracy) cannot tell the whole story.

### 7.1 Evaluation by task (slide 38)

| Task | How it is measured |
| --- | --- |
| Classification | Confusion matrix, precision, recall, F1, calibration (if the model says 80% probability, it should be right about 80% of the time) |
| Regression | MAE / RMSE, and out-of-sample performance (results on data outside training) |
| Clustering | Internal validity (e.g. how tight and separate clusters are) + whether people find them meaningful |
| Association rules | Support, confidence, lift, and whether they help in practice |

With time-based data, keep the time order so future information does not leak into the model (future leakage).

### 7.2 Confusion matrix (slide 39)

A confusion matrix is a table showing how often the model was right and wrong, and in which direction it was wrong. In the example there are 100 transactions, 20 of them real fraud (positive).

| Actual \\ Predicted | Positive (said fraud) | Negative (said legit) |
| --- | --- | --- |
| **Positive (really fraud)** | 18 — TP | 2 — FN |
| **Negative (really legit)** | 8 — FP | 72 — TN |

- **TP (true positive):** fraud, and the model said fraud. Correct.
- **FN (false negative):** fraud, but the model missed it. A missed fraud.
- **FP (false positive):** a legit transaction the model called fraud. A false alarm.
- **TN (true negative):** a legit transaction the model called legit.

![\text{Precision} = \frac{TP}{TP + FP} \qquad \text{Recall} = \frac{TP}{TP + FN} \qquad \text{Accuracy} = \frac{TP + TN}{N} \qquad F_1 = \frac{2 \times P \times R}{P + R}](images/formula-06.png)

- **Precision** = of those the model called fraud, how many really were = 18/26 ≈ **0.69**.
- **Recall** = of the real frauds, how many were caught = 18/20 = **0.90**.
- **Accuracy** = how many were right overall = (18 + 72)/100 = **0.90**.
- **F1** = the harmonic mean of precision and recall = 2 × 0.69 × 0.90 / (0.69 + 0.90) ≈ **0.78**.

### 7.3 Which error matters more? (slide 40)

**Situation:** a fraud classifier caught 18 of 20 frauds but also flagged 8 legit transactions as fraud.

1. **Precision and recall:** from the calculation above, precision ≈ 0.69, recall = 0.90.
2. **Is accuracy alone enough?** No. Fraud is only 20% of the data. A lazy model that always says "legit" would score 80/100 = 0.80 accuracy and still catch no fraud. On imbalanced data like this, accuracy misleads.
3. **How do error costs change the threshold?** A model usually outputs a score and says fraud above a threshold.
   - If a missed fraud is costly (e.g. a customer loses 50,000 taka), lower the threshold. Recall rises, but so do false alarms.
   - If false alarms are costly (annoyed customers, blocked cards), raise the threshold. Precision rises, recall falls.

### 7.4 Major challenges in data mining (slide 41)

| Challenge | Simple explanation and example |
| --- | --- |
| Efficiency and scalability | The algorithm must finish in reasonable time even on millions of records |
| Parallel, distributed, stream, incremental mining | Split data across many machines; handle continuously arriving data (streams); update with new data without rerunning everything |
| High dimensionality | With thousands of attributes distance calculations lose meaning (curse of dimensionality) |
| Noise, uncertainty, incompleteness | Wrong entries, uncertain values, empty cells |
| Adding constraints and background knowledge | Use expert knowledge to drop unneeded patterns |
| Pattern evaluation and knowledge integration | Which of thousands of patterns are truly interesting, and fitting them with prior knowledge |
| Diverse kinds of data | Bioinformatics, web, software, information networks |
| Application- and domain-specific mining | Hospitals and banks have different needs |
| Security, integrity and privacy | Mining without leaking patients' or customers' personal data |

### 7.5 Common questions answered

**Question: Does "positive" mean something good?**

No. Positive is simply the class we are looking for. In fraud detection fraud is positive; in diagnosis having the disease is positive, even though both are bad news.

**Question: I mix up FP and FN. How do I remember?**

The second word is what the model said (Positive/Negative); the first word is whether that was right (True/False). False positive = the model said positive but was wrong (really legit). False negative = the model said negative but was wrong (really fraud).

**Question: When does precision matter more, and when recall?**

When missing something is dangerous, recall matters: cancer screening, fraud detection. When false alarms do harm, precision matters: a spam filter (losing an important email to spam hurts), or suspecting someone of a crime.

**Question: Why does F1 use the harmonic mean instead of the ordinary average?**

The harmonic mean is low whenever either value is low, so it cannot hide a weakness. With precision 1.0 and recall 0.1 the ordinary average is 0.55 (sounds fine), but F1 = 2 × 1.0 × 0.1 / (1.0 + 0.1) ≈ 0.18, which shows the real weakness.

**Question: What is imbalanced data?**

When one class is much rarer than the other, e.g. only 10 frauds in 1,000 transactions. Then even a lazy model that says "all legit" gets 99% accuracy. So on such data we look at precision, recall and F1.

**Question: What does calibration mean?**

Whether the probabilities the model gives come true. If about 80% of the transactions the model calls "80% fraud" really are fraud, the model is well-calibrated. Setting a threshold relies on trusting these probabilities.

**Question: What is out-of-sample performance?**

The model's results on data it did not learn from. Results on training data are always over-optimistic, so true quality only shows on out-of-sample (test) data.

**Remember:** Precision = TP/(TP+FP), Recall = TP/(TP+FN); on imbalanced data do not look at accuracy alone.

## Chapter 8: The Data Warehouse and its Four Properties (slides 42–50)

A data warehouse is a central store that brings together data from many sources, cleans and organises it, and keeps many years of history, built for analysis and decision-making. The course's second part starts at slide 42: data warehousing and OLAP technology for data mining.

### 8.1 What is a data warehouse? (slides 43–45)

- It is like a large storehouse where data from different places is brought in and arranged.
- Data from separate sources such as sales, customers and inventory comes to one centre.
- Important decisions, such as understanding trends or predicting the future, can be made from it.

Formal definition (slide 44): a **single, complete and consistent** store of data obtained from various sources, which users can understand and use in a business context.

**Analogy (slide 45):** a library, where books (data) from many publishers (sources) are arranged in one place by rules.

| Where | What is combined | What we learn |
| --- | --- | --- |
| Retail store | Sales, customer feedback, inventory | Which products sell most |
| University | Attendance, grades, courses | Year-to-year trends in results |

### 8.2 Data warehousing: a process (slide 46)

- It is a relational or multidimensional DBMS designed to support management decision-making.
- It is a copy of transaction data, specially organised for querying and reporting.
- Data warehousing is the technique of combining and managing data from many sources to answer business questions and make decisions that were impossible before.

**W. H. Inmon's definition (memorise it):** "A data warehouse is a subject-oriented, integrated, time-variant, and non-volatile collection of data in support of management's decision-making process."

![Inmon's definition: four properties together make a data warehouse](images/06-dw-four-properties.png)

*Inmon's definition: four properties together make a data warehouse (the four pillars of a data warehouse · Inmon)*

### 8.3 Subject-oriented (slide 47)

- Data is organised around major subjects: customer, product, sales.
- The focus is modeling and analysis for decision-makers, not daily operations or transaction processing.
- It drops data that does not help decisions and gives a simple, concise view.

Example: a bank's software is organised as separate applications (loans, savings, cards). A warehouse organises by subject: under "Customer", all of one customer's relationships are together.

### 8.4 Integrated (slide 48)

Data comes from several different (heterogeneous) sources: relational databases, flat files (CSV), online transaction records. Data cleaning and integration bring everything into one format: naming, encoding and units all made the same.

| Item | Source A | Source B | In the warehouse |
| --- | --- | --- | --- |
| Gender code | M / F | 1 / 0 | Male / Female |
| Hotel price | USD, with tax, with breakfast | BDT, without tax, without breakfast | BDT with tax; breakfast included or not in a separate column |
| Date | 17/12/26 | 2026-12-17 | 2026-12-17 |

Data is converted like this at the moment it enters the warehouse.

### 8.5 Time-variant (slide 49)

- An operational database keeps **current** values (today's balance).
- A warehouse keeps **historical** data, usually for the last 5–10 years.
- Every key structure in the warehouse contains a time element, explicitly or implicitly; keys of operational data may or may not.

Example: a bank's operational DB has one row for Rahim: (Rahim, balance 50,000). The warehouse has monthly rows: (Rahim, Jan-2026, 40,000), (Rahim, Feb-2026, 45,000) … so monthly or yearly growth can be seen.

### 8.6 Non-volatile (slide 50)

- A **physically separate** store of data transformed from the operational environment.
- Once stored, data stays fixed and does not change; there are no daily updates here.
- So transaction processing, recovery and concurrency control (preventing conflicts when many write at once) are not needed.
- Only two operations: **initial loading** and **access** (reading).

Example: once last month's sales figures are in the warehouse nobody changes them; the new month's data is added as new rows.

### 8.7 Common questions answered

**Question: Why do we need a separate data warehouse when we have a database?**

For three reasons. First, running heavy analysis on the operational database slows daily work (sales, transactions). Second, the operational database keeps only current values; old values are deleted or overwritten, so history is lost. Third, an organisation's data sits in many separate systems that must be brought together.

**Question: If it is non-volatile, how is wrong data in the warehouse fixed?**

There are no daily updates, but corrected data can be added in the next load, or the wrong part can be reloaded. The point is that users do not change records every day; data arrives in controlled batches.

**Question: Are time-variant and non-volatile the same thing?**

No. Time-variant means every record carries time and many years of history are kept. Non-volatile means a stored record is never changed. Together they let the warehouse keep a permanent snapshot of each point in time.

**Question: What are recovery and concurrency control, and why does a warehouse not need them?**

Recovery restores data to a correct state after a sudden crash by undoing or completing half-finished transactions. Concurrency control prevents conflicts when two people change the same record at once. In a warehouse users only read, never write, so this complex machinery is not needed.

**Question: What exactly does subject-oriented mean? Give an example.**

Operational systems are organised by task: sales software, delivery software, complaints software. A warehouse is organised by subject: under "Customer", one customer's purchases, deliveries and complaints are all together. So questions like "which kinds of customers complain most?" are easy to answer.

**Remember (SITN):** Subject-oriented, Integrated, Time-variant, Non-volatile.
## Chapter 9: Architecture, Warehouse Models, ETL and Metadata (slides 51–57)

A data warehouse works in three tiers: storage at the bottom, fast OLAP analysis in the middle, and user tools on top. Data travels from the sources into the warehouse through ETL.

### 9.1 Multi-tiered architecture (slide 51)

![Sources → warehouse → OLAP → users: a three-tier structure](images/07-dw-architecture.png)

*Sources → warehouse → OLAP → users: a three-tier structure (multi-tiered data warehouse architecture · three tiers)*

1. **Data sources:** operational databases such as a shop's POS or a bank's software, plus external files or web data.
2. **Extract, transform, load, refresh (ETL):** pull data from the sources, clean and transform it, load it into the warehouse, and update it regularly.
3. **Data storage (bottom tier):** the main data warehouse, department-level data marts, metadata (descriptions of the data), and the monitor & integrator (watches sources for changes and merges new data).
4. **OLAP server (middle tier):** the OLAP engine serves warehouse data in multidimensional form (cubes).
5. **Front-end tools (top tier):** analysis, query, reporting and data mining tools that users work with directly.

### 9.2 Three warehouse models (slides 52–55)

| Model | Meaning | Analogy | When it is used |
| --- | --- | --- | --- |
| Enterprise warehouse | A central, integrated store of every subject (sales, operations, finance, HR) for the whole organisation | A national library with books on every subject | Long-term strategic decisions, company-wide reports |
| Data mart | A small, focused part for one department (marketing, sales) | A university's engineering library with only technical books | The marketing team's campaign dashboard |
| Virtual / federated warehouse | Shows data from many sources in real time when needed, without copying it all to one place | Searching many libraries through Google instead of keeping the books yourself | Real-time dashboards, quick integration without copies |

Data marts come in two kinds:

- **Dependent data mart:** takes its data from the main warehouse. So its numbers agree with the warehouse.
- **Independent data mart:** built separately, from the department's own or external sources. Quick to build, but its numbers may disagree with other departments'.

### 9.3 ETL: extraction, transformation, loading (slide 56)

| Step | Job | Example (a supershop chain) |
| --- | --- | --- |
| Extraction | Pull data from multiple, different and external sources | Every branch's POS database and suppliers' Excel files |
| Cleaning | Find errors and fix them where possible | Fix a price of −50 taka or a blank product name |
| Transformation | Convert from old (legacy) formats to the warehouse format | All dates YYYY-MM-DD, all prices in BDT |
| Load | Sort, summarise, consolidate, compute views, check integrity, build indexes and partitions | Monthly summaries from daily sales, partitions by year |
| Refresh | Carry changes in the sources into the warehouse | Add today's new sales every night |

### 9.4 Metadata (slide 57)

Metadata is **data about data**: it defines the objects in the warehouse. Like a library catalogue card: not the book, but the book's description.

| Kind | What it holds | Example |
| --- | --- | --- |
| Structural | Table definitions, keys, fields, dimensions, measures | The "amount" column in the Sales table is in BDT; Time is a dimension |
| Operational | Refresh times, failed jobs, data quality, ownership | "Last refresh 2 a.m. yesterday, 3 rows rejected" |
| Lineage | Transformations and calculations from source to destination | "Net sales = gross − returns − discount, from POS" |

Without provenance (where data came from and how it changed), an analyst cannot be sure of rebuilding the same report and getting the same result.

### 9.5 Common questions answered

**Question: Why build a data mart when there is a warehouse?**

The full warehouse can be huge and slow, and one department does not need all the data. A data mart is small and holds only relevant data, so queries are fast and the department can run it itself.

**Question: Which is better, a dependent or an independent data mart?**

A dependent data mart is better, because everyone takes data from the same warehouse, so departments' numbers agree. An independent data mart is quicker to build, but marketing and sales might show two different sales figures for the same month.

**Question: How often does refresh happen?**

As needed. Most organisations refresh once a day at night, when operational systems are not busy. The more frequent the refresh, the fresher the data, but the higher the cost and load.

**Question: What are indexes and partitions in the load step?**

An index is like a book's table of contents: specific rows are found quickly without reading the whole table. A partition splits a big table into pieces, e.g. by year; then a question about 2026 reads only that piece.

**Question: What does the monitor & integrator do?**

The monitor watches what changed in each source, and the integrator fits that new or changed data into the warehouse format and adds it. Together they make refresh possible.

**Question: What is the drawback of a virtual warehouse?**

Every query has to fetch data from the original sources, so answers are slow and the source systems are loaded. And if a source deletes old data, the history is lost too.

**Question: What goes wrong without metadata?**

An analyst will not know which source a column's values came from or how they were computed, or when the data was last updated. So when two reports' numbers disagree the cause cannot be traced, and nobody can be sure that rebuilding a report gives the same result.

**Remember:** three tiers = warehouse server (bottom), OLAP server (middle), front end (top); three models = enterprise, data mart, virtual; ETL = extract → clean → transform → load → refresh.

## Chapter 10: OLTP vs OLAP (slides 58–66)

OLTP records daily transactions (one sale, one cash withdrawal); OLAP analyses the accumulated history to support decisions. One is the shop's cash counter, the other is the owner's year-end ledger.

### 10.1 OLTP: online transaction processing (slides 58–60)

OLTP is a kind of database system optimised to handle transactions in real time. It is built for daily work, not analysis.

| Feature | Explanation | Example |
| --- | --- | --- |
| Purpose | Process transactions: orders, payments, inventory updates | A shop's POS machine records every purchase |
| Current data | Current, live data | How many bars of soap are in the store right now |
| High volume | Countless small, frequent transactions | Thousands of bKash transactions per second before Eid |
| Detailed data | Record-level detail | Every individual sale |
| Normalised schema | Data split across many related tables to reduce redundancy | Separate Customers, Orders, Products tables |
| Workload | Heavy read-write, simple and specific queries | Update one order's status |
| Users | People and applications doing daily work | Bank tellers, shop cashiers |

Note the example on slide 58: "What was the average cost of phone calls in Dhaka between 9 a.m. and 5 p.m. in December?" This is not one transaction but an average over millions of calls across time, place and month. Such **multidimensional queries** need different data organisation, access methods and implementation, which OLTP cannot provide. That is where the warehouse and OLAP come in.

### 10.2 OLTP vs data warehouse (slides 61, 78)

A full comparison of the operational database (OLTP) and the data warehouse (OLAP):

| Aspect | OLTP (operational DB) | Data warehouse / OLAP |
| --- | --- | --- |
| Users | Clerks, IT professionals | Knowledge workers (managers, analysts) |
| Function | Daily operations | Decision support |
| DB design | Application-oriented (ER model) | Subject-oriented (star schema) |
| Data | Current, detailed, flat relational, isolated | Historical, summarised, multidimensional, integrated |
| Usage | Repetitive | Ad hoc (new questions as needed) |
| Access | Read/write, index on primary key | Mostly read, many scans |
| Unit of work | Short, simple transaction | Complex query |
| Records accessed | Tens | Millions |
| Number of users | Thousands | Hundreds |
| DB size | MB–GB | GB–TB or more |
| Metric | Transaction throughput | Query throughput, response time |

### 10.3 OLAP: online analytical processing (slides 62–64)

OLAP is the technology for analysing huge data to support decisions; it makes complex queries and multidimensional analysis possible. Five features:

1. **Multidimensional analysis:** data can be viewed from many sides (dimensions): time, product, region, customer. E.g. a sales manager looks at "revenue in 2026, in Bangladesh, in the electronics category".
2. **Data aggregation:** summaries at different levels: weekly sales → monthly → yearly.
3. **Fast query performance:** pre-computed aggregations and optimised indexing. If total sales are already added up, the answer comes instantly.
4. **User-friendly interface:** pivot tables, dashboards.
5. **Integration with data mining:** clustering, association and classification run on OLAP data to reveal hidden patterns.

### 10.4 OLTP vs OLAP: summary (slide 65)

| Aspect | OLTP | OLAP |
| --- | --- | --- |
| Main goal | Record transactions | Analyse data |
| Typical query | Small insert / update / read | Aggregation and join |
| Data | Current operations | Current + historical |
| Users | Applications / staff | Analysts / managers |
| Performance measure | Latency / throughput (transactions per second) | Query latency / throughput (how fast complex queries run) |

### 10.5 Exercise answer: OLTP or OLAP? (slide 66)

A shop handles purchases and builds a dashboard of five years of monthly sales.

1. **Recording a new purchase** → **OLTP** (small, insert one row).
2. **Yearly sales by region** → **OLAP** (aggregation over many rows, historical data).
3. **Why put analysis queries in a separate data store?**
   - *Workload contention:* heavy analysis queries on the same database would slow billing at the cash counter, and customers would wait in line.
   - *Data integration:* five years of history and data from other sources (online store, warehouse) are not in OLTP; the warehouse brings them together.

### 10.6 Common questions answered

**Question: What are a normalised schema and a star schema?**

In a normalised schema data is split into many small tables so no fact is written twice. E.g. a customer's address is only in the Customers table, and an order holds only the customer ID. This makes updates easy and accurate, so it is used in OLTP. A star schema has one fact table in the middle (each sale's quantity and amount) with dimension tables around it (Product, Time, Store, Customer), like a star. Fewer joins make analysis fast, so it is used in warehouses.

**Question: What is the ER model?**

The entity-relationship model: a database design method that draws entities (such as Customer, Order) and their relationships (one customer places many orders) and turns them into tables. It is the usual method for OLTP design.

**Question: What is the difference between latency and throughput?**

Latency is how long one job takes to finish (2 seconds for one query). Throughput is how many jobs finish in a given time (5,000 transactions per second). In OLTP both matter because there are countless small jobs; in OLAP the key is how fast complex queries are answered.

**Question: What does ad hoc query mean?**

A question not planned in advance, made up when needed. E.g. a manager suddenly wants to know "which colour of saree sold most in Chattogram last Eid". OLAP is built for such questions; in OLTP questions are usually fixed and repetitive.

**Question: Is OLAP data mining?**

No. OLAP answers questions the user asks and shows summaries: "how much did each region sell?". Data mining looks by itself for patterns the user did not ask about. The two can be used together: pick the right slice of data with OLAP and run mining on it (called OLAP mining).

**Remember:** OLTP = writing (small, current, normalised); OLAP = reading and analysis (large, historical, multidimensional).
## Chapter 11: Data Cube, OLAP Operations and Measures (slides 67–80)

A data cube is a way to arrange data along many dimensions, and OLAP operations are the ways to rotate, cut and zoom that cube.

### 11.0 Why do we need a data cube?

Understand the problem first. In a supershop chain's sales table every sale is one row, about ten million rows a year:

| Date | Product | Branch | Region | Qty | Amount (taka) |
| --- | --- | --- | --- | --- | --- |
| 2026-04-03 | Phone | Gulshan | Dhaka | 1 | 25,000 |
| 2026-04-03 | TV | Agrabad | Chattogram | 1 | 48,000 |
| 2026-04-04 | Phone | Mirpur | Dhaka | 2 | 50,000 |
| … | … | … | … | … | … |

The manager asks: "How many phones were sold in Dhaka in Q2?" Without a cube the computer must read ten million rows, match the conditions and add up. The next question ("and in Q3?") reads all ten million rows again. Each question may take minutes.

A data cube solves this: the total sales of every (Product, Quarter, Region) combination is computed in advance. Three products × four quarters × three regions = only 36 cells. When a question comes, reading one cell gives the answer.

![The answer comes instantly from a cube that was summed in advance](images/08-why-cube.png)

*The answer comes instantly from a cube that was summed in advance (why a cube is fast · it is pre-summed)*

So a cube has three advantages: (1) answers are fast because the sums are already done; (2) a manager can look from many sides with simple operations such as roll-up and slice, without knowing SQL; (3) it produces compact, clean input for data mining.

### 11.1 What is a data cube? (slide 67)

- It is the multidimensional form used in OLAP, enabling fast queries, analysis and visualization.
- Think of it as an n-dimensional array; each dimension is an attribute (product, location, time).
- The values inside are **measures** (aggregated numbers): total sales, profit margin, inventory.
- Example: in a 3D cube the dimensions are Product, Time, Region and the measure is Sales. Each cell = the sales of one product, at one time, in one region.

![Data cube: each cell = Sales for one combination of three dimensions](images/09-data-cube.png)

*Data cube: each cell = Sales for one combination of three dimensions (3D data cube · Product × Time × Region, measure = Sales (example numbers))*

The front face is Dhaka's data; the layers behind are Chattogram and Khulna. So reading one number takes three answers: which product, which time, which region.

#### Names of the cube's parts, in one example

A few words need to be clear before the cube makes sense. The whole chapter follows one small company's sales: three products, four quarters, three regions.

| Term | Meaning | In this example |
| --- | --- | --- |
| Fact table | One row per event (sale), holding dimension keys and measures | Each sale: which product, when, where, how many units |
| Dimension | A side from which we view the data; one axis of the cube | Product, Time, Region |
| Dimension table | Detailed information about one dimension | Product table: name, category, price |
| Member | One value of a dimension | TV, Q1, Dhaka |
| Measure | The number we measure and add up | Sales (units) |
| Cell | The box you get by taking one member from every dimension | (Phone, Q3, Dhaka) = 350 |
| Concept hierarchy | The levels of a dimension, bottom to top | Quarter → Year; City → Country |

Number of cells = the product of each dimension's member count: 3 × 4 × 3 = 36. Each cell's value comes from adding many rows of the fact table:

![Many fact table rows add up to one cube cell](images/10-fact-to-cell.png)

*Many fact table rows add up to one cube cell (fact table to cell · three rows sum to one value)*

The whole cube for this example is in the three tables below, one layer per region (numbers = units sold). All the following operations use these numbers.

| Region = Dhaka | Q1 | Q2 | Q3 | Q4 |
| --- | --- | --- | --- | --- |
| TV | 120 | 95 | 140 | 160 |
| Phone | 300 | 280 | 350 | 410 |
| Laptop | 80 | 70 | 90 | 120 |

| Region = Chattogram | Q1 | Q2 | Q3 | Q4 |
| --- | --- | --- | --- | --- |
| TV | 90 | 80 | 100 | 130 |
| Phone | 210 | 190 | 240 | 280 |
| Laptop | 60 | 55 | 70 | 85 |

| Region = Khulna | Q1 | Q2 | Q3 | Q4 |
| --- | --- | --- | --- | --- |
| TV | 60 | 50 | 70 | 80 |
| Phone | 150 | 140 | 170 | 200 |
| Laptop | 40 | 35 | 45 | 60 |

Adding all 36 cells gives total sales of 4905. This is the cube's very top value (the apex).

### 11.2 Data cube aggregation and cuboids (slides 68–69)

Aggregating the same cube at different levels gives smaller cubes, or **cuboids**. With n dimensions there are 2ⁿ cuboids. With three dimensions, 2³ = 8:

| Level | Cuboid | Meaning |
| --- | --- | --- |
| 0-D (apex) | (all) | Total sales over all regions, all products, all time: a single number |
| 1-D | (product), (time), (region) | Total per product, per quarter, per region |
| 2-D | (product, time), (product, region), (time, region) | Tables over two dimensions |
| 3-D (base) | (product, time, region) | The most detailed, the cube in the picture above |

![8 cuboids from 3 dimensions: the higher up, the more aggregated](images/11-cuboid-lattice.png)

*8 cuboids from 3 dimensions: the higher up, the more aggregated (cuboid lattice · 3 dimensions, 8 cuboids)*

Every line is a roll-up: dropping one dimension from a lower cuboid and summing gives the cuboid above. E.g. dropping region from (product, time, region) gives (product, time), and dropping everything leaves one total, all.

Example: adding Phone's four quarters in the Dhaka layer gives 300 + 280 + 350 + 410 = 1340, one cell of the (product, region) cuboid.

#### How many cuboids are there, and which should be computed in advance?

Without hierarchies, n dimensions give 2ⁿ cuboids, because each dimension has two choices: keep it or drop it. In our example 2³ = 8. Each one's cell count:

| Cuboid | Cells |
| --- | --- |
| (Product, Time, Region): base | 3 × 4 × 3 = 36 |
| (Product, Time) | 3 × 4 = 12 |
| (Product, Region) | 3 × 3 = 9 |
| (Time, Region) | 4 × 3 = 12 |
| (Product) | 3 |
| (Time) | 4 |
| (Region) | 3 |
| (all): apex | 1 |
| Total | 80 |

If a dimension has a concept hierarchy, each level gives separate cuboids. Then the textbook (Han, Kamber and Pei) formula is:

![T = \prod_{i=1}^{n} (L_i + 1)](images/formula-07.png)

Here L\_i = the number of levels of the i-th dimension (excluding "all"), and +1 is for the "all" level. Example: with Quarter → Year in Time (L = 2), Product → Category in Product (L = 2), and City → Division → Country in Region (L = 3), T = 3 × 3 × 4 = 36 cuboids. Adding even a few dimensions or levels makes the number grow fast.

So computing (materializing) every cuboid in advance is not always possible. There are three paths:

| Approach | What it does | Advantage | Drawback |
| --- | --- | --- | --- |
| No materialization | Computes nothing in advance | No extra space | Every question is slow |
| Full materialization | Computes all cuboids in advance | Every question is fast | Needs a lot of space and time |
| Partial materialization | Keeps some heavily used cuboids | Balances space and speed | You must choose which to keep |

In practice partial materialization is most common. A cuboid that is not stored can be produced quickly by summing a stored cuboid below it. E.g. (Product) from (Product, Time): Phone = 660 + 610 + 760 + 890 = 2920.

### 11.3 OLAP operations (slides 70, 72)

| Operation | Meaning | Example on the cube above |
| --- | --- | --- |
| Roll-up (drill-up) | Sum by climbing a concept hierarchy or dropping a dimension | Quarter → Year: yearly sales of Phone in Dhaka = 1340 |
| Drill-down | The reverse of roll-up, seeing more detail | Year → Quarter → Month |
| Slice | Cut one piece by fixing one value of one dimension | Region = Dhaka → only the front face (a Product × Quarter table) |
| Dice | A smaller sub-cube from conditions on two or more dimensions | Product ∈ {TV, Phone}, Quarter ∈ {Q1, Q2}, Region ∈ {Dhaka, Khulna} |
| Pivot (rotate) | Swap axes; the data stays the same | Product in rows, Region in columns → Region in rows, Product in columns |

![The five OLAP operations at a glance](images/12-olap-operations.png)

*The five OLAP operations at a glance (five OLAP operations · what changes, in pictures)*

Which question each operation answers, what changes in the cube, and roughly what plain SQL would give the same result:

| Operation | Kind of question | What changes | Roughly the same in SQL |
| --- | --- | --- | --- |
| Roll-up | "What is the total for the whole year?" | Detail shrinks and numbers are summed; a dimension's level goes up or a dimension is dropped | GROUP BY product, year (quarter dropped) |
| Drill-down | "Which quarter of this year sold less?" | Detail grows; the level goes down | GROUP BY product, year, quarter |
| Slice | "Show only Dhaka" | One dimension is fixed to one value, so there is one dimension fewer | WHERE region = 'Dhaka' |
| Dice | "Show TV and Phone for the first two quarters" | Sets of values chosen in several dimensions; the number of dimensions stays the same | WHERE product IN ('TV','Phone') AND quarter IN ('Q1','Q2') |
| Pivot | "Show the regions in rows" | Nothing is summed or dropped; only rows and columns swap | Same result, only the presentation (crosstab) rotated |

Why do these get separate names? Because this is how managers usually think: first the big picture (roll-up), then going into a spot where a problem shows (drill-down), focusing on one region (slice), comparing a few products and periods (dice), and rotating the table as convenient (pivot). These five handle almost every analytical question.

Slide 70 calls slice "selecting one dimension"; the precise meaning is fixing one value of one dimension (e.g. Year = 2026). So one dimension disappears. In a dice no dimension disappears; only the range of values in each shrinks.

**Pivot example** (Q1, illustrative numbers):

| Before pivot | Dhaka | Khulna |
| --- | --- | --- |
| TV | 120 | 60 |
| Phone | 300 | 150 |

| After pivot | TV | Phone |
| --- | --- | --- |
| Dhaka | 120 | 300 |
| Khulna | 60 | 150 |

### 11.3a Each operation on the same example, with numbers

The table above says what each operation does. Here we work every operation by hand on the three regional tables from 11.1, so it is clear where each number comes from. First, at a glance, how each operation changes the cube's shape:

![Each operation changes the cube's shape differently](images/13-operation-shapes.png)

*Each operation changes the cube's shape differently (cube shape by operation · 6 paths)*

#### 1. Roll-up: from detail to summary

Roll-up happens in two ways.

**(a) Climbing the concept hierarchy: Quarter → Year.** The four quarters of each product-region pair are added. E.g. Phone, Dhaka: 300 + 280 + 350 + 410 = 1340. So 36 cells become 9:

| Year total | Dhaka | Chattogram | Khulna |
| --- | --- | --- | --- |
| TV | 515 | 400 | 260 |
| Phone | 1340 | 920 | 660 |
| Laptop | 360 | 270 | 180 |

The Time dimension is still there; it has only moved from the Quarter level to the Year level.

**(b) Dropping a whole dimension: Region → all.** The three regions' values are added. E.g. Phone, Q1: 300 + 210 + 150 = 660. The result is the 2-D cuboid (Product, Time):

| All regions | Q1 | Q2 | Q3 | Q4 | Year |
| --- | --- | --- | --- | --- | --- |
| TV | 270 | 225 | 310 | 370 | 1175 |
| Phone | 660 | 610 | 760 | 890 | 2920 |
| Laptop | 180 | 160 | 205 | 265 | 810 |

Rolling up further eventually reaches the apex: 1175 + 2920 + 810 = 4905.

**When it is needed:** when the manager wants the big picture, e.g. "which product sold most this year?" Answer: Phone, 2920 units.

#### 2. Drill-down: from summary to detail

Drill-down is the exact reverse of roll-up. Phone in Dhaka's yearly 1340 breaks back into quarters: 300, 280, 350, 410. Now Q2 (280) shows up as the weakest, which the yearly total hid. Bringing back a dropped dimension is also drill-down: adding Region back to (Product, Time) splits Phone Q1's 660 into Dhaka 300, Chattogram 210, Khulna 150.

**Condition:** the detailed data must be kept in the warehouse. If only quarterly data is kept, you cannot drill down to months.

#### 3. Slice: one value in one dimension

Fixing one dimension to one value pulls a thin layer out of the cube; the result is a 2-D table. Region = Dhaka gives exactly the Dhaka table from 11.1. You can cut from another side too, e.g. Time = Q1:

| Q1 | Dhaka | Chattogram | Khulna |
| --- | --- | --- | --- |
| TV | 120 | 90 | 60 |
| Phone | 300 | 210 | 150 |
| Laptop | 80 | 60 | 40 |

After a slice the fixed dimension is no longer an axis, only a condition. So 3 dimensions become 2, and 36 cells become 9 (Time = Q1) or 12 (Region = Dhaka). In SQL this is one WHERE condition: `WHERE quarter = 'Q1'`.

#### 4. Dice: sets of values in several dimensions

In a dice we set conditions on two or more dimensions at once, with one or more values in each. Example: Region ∈ {Dhaka, Khulna}, Product ∈ {TV, Phone}, Quarter ∈ {Q1, Q2}. The result is a small cube of 2 × 2 × 2 = 8 cells:

| Dhaka | Q1 | Q2 |
| --- | --- | --- |
| TV | 120 | 95 |
| Phone | 300 | 280 |

| Khulna | Q1 | Q2 |
| --- | --- | --- |
| TV | 60 | 50 |
| Phone | 150 | 140 |

**Difference between slice and dice:**

| Aspect | Slice | Dice |
| --- | --- | --- |
| Condition | One value in one dimension | Sets of values in several dimensions |
| Dimensions of the result | One fewer (3 → 2) | The same (3 → 3) |
| What the result looks like | A table (thin layer) | A small cube (sub-cube) |
| SQL | `WHERE region = 'Dhaka'` | `WHERE region IN (…) AND product IN (…) AND quarter IN (…)` |

#### 5. Pivot: rotating the axes

Pivot adds or removes no numbers. It only swaps which dimension is in the rows and which in the columns. With the yearly totals:

| Before | Dhaka | Chattogram | Khulna |
| --- | --- | --- | --- |
| TV | 515 | 400 | 260 |
| Phone | 1340 | 920 | 660 |
| Laptop | 360 | 270 | 180 |

| After | TV | Phone | Laptop |
| --- | --- | --- | --- |
| Dhaka | 515 | 1340 | 360 |
| Chattogram | 400 | 920 | 270 |
| Khulna | 260 | 660 | 180 |

The "before" table makes it easy to compare one product across regions; the "after" table makes it easy to compare products within one region. The numbers stay the same; the arrangement changes with the question.

#### 6. In practice operations run one after another

An analyst rarely stops at one operation. Suppose the question is: "Where and when are phones selling poorly?"

![Operations run one after another to answer one question](images/14-operation-chain.png)

*Operations run one after another to answer one question (four operations in a row for one question)*

1. **Roll-up** (Quarter → Year): Phone's yearly totals are Dhaka 1340, Chattogram 920, Khulna 660. Khulna is lowest.
2. **Slice** (Region = Khulna): take only Khulna's table.
3. **Drill-down** (Year → Quarter): Phone in Khulna is 150, 140, 170, 200. Q2 is lowest.
4. **Pivot**: arrange Quarter in rows and Product in columns to build the report.

Result: "Phone sales were lowest in Khulna in Q2 (140)". The cube keeps every sum ready, so each step's answer comes instantly.

#### 7. At a glance: what each operation changes

| Operation | Cube shape | Cells | Dimensions |
| --- | --- | --- | --- |
| Roll-up (Quarter → Year) | 3 × 4 × 3 → 3 × 1 × 3 | 36 → 9 | Stays 3; Time now at Year level |
| Roll-up (drop Region) | 3 × 4 × 3 → 3 × 4 | 36 → 12 | 3 → 2 |
| Drill-down (Year → Quarter) | 3 × 1 × 3 → 3 × 4 × 3 | 9 → 36 | Same |
| Slice (Region = Dhaka) | 3 × 4 × 3 → 3 × 4 | 36 → 12 | 3 → 2 |
| Dice (2 values each) | 3 × 4 × 3 → 2 × 2 × 2 | 36 → 8 | 3 → 3 |
| Pivot | Same, axes rotated | Same | Same |

### 11.4 Roll-up: from daily to monthly (slide 71)

A shop sold 100, 120 and 80 units over three days.

1. Roll-up adds the daily values: 100 + 120 + 80 = **300** units.
2. Drill-down goes back to the daily level, but only if the daily detail is stored. If only the monthly 300 is kept, how much sold on each day can no longer be known.
3. The summing rule differs by measure. For averages, keep SUM and COUNT, not group averages (see 11.6).

### 11.5 Exercise answer: using the cube correctly (slide 73)

Cube: Product, Region, Month; measure Revenue.

1. **Total yearly revenue** → **Roll-up** (Month → Year, and if needed also summing over Product and Region).
2. **Phones sold in Dhaka in January–March** → **Dice** (Product = Phone, Region = Dhaka, Month ∈ {Jan, Feb, Mar}).
3. **Swap Product rows and Region columns** → **Pivot**.

### 11.6 Three classes of measures (slides 74–76)

The one question: if we split the data into pieces and compute a result for each piece, can combining those give the result for the whole data?

| Class | Core idea | Examples |
| --- | --- | --- |
| Distributive | Piece results combine directly into the result (breakable & summable) | SUM, COUNT, MIN, MAX |
| Algebraic | The result comes from a formula over a few distributive measures | AVERAGE = SUM / COUNT, VARIANCE |
| Holistic | No result without seeing all the data | MEDIAN, MODE, PERCENTILE |

![Two questions decide a measure's class](images/15-measure-types.png)

*Two questions decide a measure's class (flowchart for identifying a measure's class)*

**Why does this split matter?** In a cube, upper cuboids (e.g. yearly totals) are built from lower ones (by quarter). If the measure is distributive, just add the lower cells; no raw data is needed, so it is very cheap. If algebraic, it is enough to keep a few distributive values in each cell (e.g. SUM and COUNT for AVG); still cheap. If holistic, it cannot be built from lower cells and the raw data must be scanned each time, which is expensive; in practice approximate values are stored.

A simple rule: never store AVG or VARIANCE directly in a cube; keep SUM, COUNT and, when needed, SUM of squares, and the correct average and variance can be computed at any level.

**Distributive example:** Dhaka branch sales 500, Khulna 300 → total SUM = 800. MAX works the same way: the larger of the two branches' MAX.

**Algebraic example (slide 75):** we want the company's average salary. Keep SUM(salary) and COUNT(employees) per department, then add all departments' SUMs and divide by the sum of all COUNTs. Variance needs three distributive measures (SUM, SUM of squares, COUNT):

![\text{Variance} = \frac{\sum x^2 - \frac{(\sum x)^2}{N}}{N}](images/formula-08.png)

**Holistic example:** piece A = {1, 2, 9}, median 2; piece B = {3, 4, 5}, median 4. The median of the whole data {1, 2, 3, 4, 5, 9} = (3 + 4)/2 = 3.5. Knowing only 2 and 4, 3.5 cannot be found; all values must be sorted and inspected. So holistic measures are hard to precompute in a cube, and approximations are usually used.

### 11.7 Why the average of averages is wrong (slide 77)

Class A: 10 students, average 80. Class B: 30 students, average 60.

1. Wrong method (unweighted): (80 + 60) / 2 = 70.
2. Right method (weighted): (10×80 + 30×60) / 40 = (800 + 1800) / 40 = **65**.
3. Reason: Class B has three times as many students, so its average carries more weight. So keep each group's SUM and COUNT in a cube, not just the average.

![To combine averages, combine SUM and COUNT, not the averages](images/16-avg-of-avg.png)

*To combine averages, combine SUM and COUNT, not the averages (why the average of averages is wrong · the right way with SUM and COUNT)*

This is a direct use of an algebraic measure: keeping each group's SUM and COUNT gives the correct average at any roll-up (department to university, month to year).

### 11.8 Drawbacks of a data warehouse (slide 79)

- **Not suited to unstructured data:** images, video and free text do not fit easily into tables.
- **Latency:** ETL takes time, so warehouse data is somewhat old (e.g. only up to last night).
- **Cost:** high cost over its lifetime, and high maintenance cost.
- **Quickly outdated:** when the business changes the structure goes stale, which carries a cost of giving weak information.
- **Blurred line with operational systems:** the same work may be built in two places, or work that belongs in an operational system may be built in the warehouse (and vice versa).

### 11.9 Guidance for the assignment (slide 80)

**Task:** compare yearly average GPA by department while protecting students' privacy.

1. **Dimensions and measure:** dimensions = Department, Year (optionally Semester); measure = GPA. The cube stores SUM(GPA) and COUNT(students).
2. **Correct average:** combined average = Σ SUM / Σ COUNT. E.g. CSE: SUM 360, COUNT 100; EEE: SUM 170, COUNT 50 → combined average = 530/150 ≈ 3.53 (not the average of averages (3.60 + 3.40)/2 = 3.50).
3. **Privacy rule:** if a cell has fewer students than a threshold (e.g. 5 or 10), do not show the result; write "<5" (suppression). Otherwise, with a single student, that student's GPA would be revealed directly. If needed, merge small groups (roll-up).

### 11.10 Common questions answered

**Question: How do I tell a dimension from a measure?**

A dimension is a side by which data is split and viewed, usually names or categories: Product, Region, Time, Department. A measure is the number that is summed, averaged or counted: Sales, Revenue, GPA, Count. In a question, what comes after "by" or "per" is usually a dimension ("average GPA by department": dimension = department, measure = GPA).

**Question: How do I remember the difference between slice and dice?**

Slice: fix one value of one dimension (Region = Dhaka); a thin sheet comes out of the cube and one dimension disappears. Dice: give a range or set of values in several dimensions (Product ∈ {TV, Phone}, Quarter ∈ {Q1, Q2}); a small cube comes out and the number of dimensions stays the same.

**Question: How is roll-up related to the concept hierarchy?**

Roll-up climbs the concept hierarchy: day → month → year, or city → country. Without a hierarchy there is no way to know at which level to sum. The other kind of roll-up drops a whole dimension, e.g. dropping Region gives the sum over all regions.

**Question: What does a cube look like with more than three dimensions?**

It cannot be drawn, but the idea is the same: an n-dimensional array, called a hypercube. E.g. Product, Time, Region and Customer-type form a 4-D cube with 2⁴ = 16 cuboids.

**Question: What is the problem with computing every cuboid in advance?**

Computing in advance is called materialization; it makes queries very fast. But cuboids grow as 2ⁿ with the number of dimensions, and even faster when each dimension has a hierarchy, so space and time become huge. So usually only heavily used cuboids are precomputed (partial materialization).

**Question: Why is mode holistic?**

Mode is the most frequent value. Piece A's most frequent may be "red" and piece B's "blue", yet the whole data's could be "green" if green came second in both pieces. So mode cannot be found without the full count of every value.

**Question: Can you always drill down?**

No. Only when the detailed data is stored. If the warehouse keeps only monthly totals, drilling down to days is impossible.

**Remember:** slice = fix one value; dice = conditions on several dimensions; distributive (SUM) → algebraic (AVG) → holistic (MEDIAN); not the average of averages, but SUM and COUNT.
## Chapter 12: Data Mining Primitives (slides 81–100)

Data mining primitives are the basic elements that describe a mining task clearly: which data, what knowledge, what background knowledge, which yardstick, and how to show the result. Together they make up a data mining query.

### 12.1 The five primitives (slides 82–83)

Primitives fix the input, the constraints and the expected output, so users can steer mining to their own needs.

| # | Primitive | Question it answers | Example |
| --- | --- | --- | --- |
| 1 | Task-relevant data | Which data? | Customer purchases in the sales database |
| 2 | Kind of knowledge | What to look for? | Association rules |
| 3 | Background knowledge | What do we know already? | City → Country hierarchy |
| 4 | Interestingness measure | What to keep? | Support ≥ 50% |
| 5 | Presentation / visualization | How to show it? | Scatter plot, decision tree |

### 12.2 Task-relevant data (slides 84–88)

Stating which data will be mined: which database or warehouse, which part, which attributes. Five aspects:

1. **Data selection (which data):** to analyse customer purchases take the Sales Transactions table, not Employee Records.
2. **Relevant attributes (which features):** to predict customer churn (customers leaving), purchase frequency, last purchase date and number of complaints are useful. Customer ID or home address are irrelevant; drop them.
3. **Data constraints (filters):** a bank may look only at loans > $50,000; a supermarket only at December for holiday sales.
4. **Data granularity:** raw data = each individual purchase; aggregated data = total sales by region. To see monthly trends, aggregate by month.
5. **Data format:** structured (tables, Excel) vs unstructured (images, text, audio, reviews, social media posts).

**Why it matters (slide 88):** less data = faster processing; dropping irrelevant attributes = less noise and bias; good features = better accuracy.

### 12.3 Kind of knowledge to be mined (slide 89)

Saying what knowledge you want decides which mining function runs.

- Association rules: "people who buy bread also buy butter".
- Classification and prediction: is an email spam or not.
- Clustering: customer groups by purchasing behaviour.

Users may supply a template for patterns, called a **metapattern** (metarule or metaquery). Example: given "P(X, Y) ∧ Q(X, W) ⇒ buys(X, laptop)", the system looks for two conditions after which a laptop is bought, such as age(X, 20..29) ∧ income(X, 40K..49K) ⇒ buys(X, laptop).

### 12.4 Background knowledge and concept hierarchies (slides 90–91)

Background knowledge is domain knowledge that guides the search for patterns, removes uninteresting results and makes results easier to understand. For example, known fraud detection rules when mining financial transactions. Its most powerful form is the **concept hierarchy**: arranging data at several levels of abstraction so generalization (roll-up) and drill-down are possible.

![City → state/province → country → all: going up generalizes](images/17-concept-hierarchy.png)

*City → state/province → country → all: going up generalizes (location concept hierarchy · Level 0 to Level 3)*

A shop records the customer's city (level 3), but analysis can generalize it to state (level 2) or country (level 1). A Bangladeshi example: upazila → district → division → country.

### 12.5 Four kinds of concept hierarchy (slides 92–96)

| Kind | How it is built | Example |
| --- | --- | --- |
| Schema hierarchy | From relationships among attributes in the database schema; works as metadata | City → State → Country; Day → Month → Year |
| Set-grouping hierarchy | Not in the schema; values grouped into sets by domain rules; for small sets | Laptop → Electronics → Technology; age: {20…29} ⊂ young, {40…59} ⊂ middle\_aged, {60…89} ⊂ senior |
| Operation-derived hierarchy | By running an operation: splitting encoded strings, extracting information from complex objects, clustering | xyz@cs.iitm.in → login (xyz) < dept (cs) < univ (iitm) < country (in) |
| Rule-based hierarchy | Built dynamically by rules or clustering | Loyalty programme: spend < 10,000 → Low-Spender; 10–50 thousand → Regular; > 50,000 → Premium |

In set-grouping, "total or partial order" means the groups can have an order (young < middle\_aged < senior). It is used to enrich schema hierarchies. The money limits in the rule-based example are made up for illustration.

### 12.6 Interestingness measures (slides 97–98)

Mining produces thousands of patterns; interestingness measures filter out the unneeded ones. The user sets a threshold, and patterns below it are not shown. Example: the rule "people who buy milk also buy cereal" is shown only if its support is at least 50%.

| Objective (from data and statistics) | Subjective (from the user and domain) |
| --- | --- |
| Support and confidence | Domain relevance (whether it means something in this field) |
| Lift or statistical significance | Business or scientific usefulness |
| Simplicity, novelty, stability | Actionability (whether you can act on it) and cost |
|  | Fairness, risk and interpretability |

Statistically frequent does not mean valuable. E.g. the rule "people who buy rice also buy salt" has very high support, but everyone knows it; it teaches nothing new.

### 12.7 Presentation and visualization (slide 99)

How discovered patterns are shown: tables, graphs, decision trees, or rules in plain language. Users can say which form they want. Example: showing clustered customers in colours on a scatter plot (like the picture in chapter 5).

### 12.8 Example: the five primitives in fraud exploration (slide 100)

**Situation:** a bank is looking for unusual card transactions for an analyst to review.

1. **Relevant data:** take only those features of historical transactions that are known at the moment of the transaction (not later complaints).
2. **Knowledge and background:** unusual patterns and risk scores; background = merchant (kind of shop) and time context (buying on a foreign site at 3 a.m.).
3. **Evaluation:** false-alarm burden (how many wrong alerts the analyst will see), recall, privacy, and explanations for alerts.
4. **Result:** a list (queue) sorted by priority for the analyst, not an automatic explanation of causes.

### 12.9 Common questions answered

**Question: How are primitives related to a data mining query?**

The five primitives are the five parts of a query. For example: "From the sales database take the 2026 transactions (task-relevant data), look for association rules (kind of knowledge), lifting cities to divisions (background knowledge), keep those above 5% support and 60% confidence (interestingness), and show them in a table (presentation)." Writing this sentence in DMQL gives a mining query.

**Question: Who builds the concept hierarchy?**

It comes in three ways: automatically from the database schema (if city → district → division columns already exist), built by hand by a domain expert (splitting age into young, middle\_aged, senior), or built from the data by an algorithm (setting spending levels by clustering).

**Question: What happens if the interestingness threshold is too high?**

Important but rare patterns are lost. E.g. fraud is 0.1% of all transactions; with a 5% support threshold no fraud pattern will appear. So the threshold must be set according to the goal.

**Question: What is the difference between objective and subjective interestingness?**

Objective measures can be computed from the data alone: support, confidence, lift. Subjective measures depend on the user and context: whether the pattern is new to them, whether they can act on it, what it costs. The same rule may be useful to one manager and useless to another.

**Question: What is gained from a metapattern?**

If the user states in advance what shape of rule they want, the system searches only for rules of that shape. So thousands of irrelevant rules do not appear, and the search is faster too.

**Remember:** five primitives = task-relevant data, kind of knowledge, background knowledge, interestingness, presentation. Four kinds of concept hierarchy = schema, set-grouping, operation-derived, rule-based.

## Chapter 13: Data Mining Query Language — DMQL (slides 101–108)

DMQL is an SQL-like language for writing the five primitives above and running a mining task. SQL returns data; DMQL returns patterns.

### 13.1 Why a separate query language? (slides 101–103)

- A language for data mining makes flexible, effective knowledge discovery easier and brings a standard to building mining platforms, as SQL did for databases.
- But it is hard to design, because mining tasks are many (classification, clustering, association …) and each needs something different. So each task's constraints and inner techniques must be understood deeply.
- DMQL can extract many kinds of knowledge from relational databases and data warehouses at various levels of abstraction (using concept hierarchies).

It matters for three reasons: mining tasks can be written by the same rules; task-relevant data (attributes and conditions) can be specified; uninteresting results can be filtered.

### 13.2 Components of DMQL (slide 104)

Each part of DMQL expresses one primitive (following Han–Kamber):

| Primitive | DMQL clause | Meaning |
| --- | --- | --- |
| Task-relevant data | `use database`, `in relevance to`, `from`, `where`, `group by`, `having` | Which database, which attributes, under which conditions |
| Kind of knowledge | `mine characteristics` / `mine comparison` / `mine associations` / `mine classification` | What kind of pattern |
| Background knowledge | `use hierarchy … for …` | Which concept hierarchy |
| Interestingness | `with … threshold = …` | Limits on support, confidence etc. |
| Presentation | `display as` (rules, table, crosstab, chart, tree) | In what form to show it |

### 13.3 DMQL syntax: examples (slides 105–106)

Below are DMQL queries for the slide's four tasks. The real point is seeing which primitive each line expresses.

**1. Association: "people who buy bread also buy butter"**

```sql
use database Supermarket_db
mine associations as bread_butter_rules
in relevance to item_name
from transactions
where purchase_date >= '2026-01-01'
with support threshold = 5%
with confidence threshold = 60%
```

Line by line: which database → what to find (association) → which attribute → which table → which condition → which thresholds.

**2. Classification: is a customer Loyal or Non-Loyal**

```sql
use database Supermarket_db
mine classification as loyalty_model
analyze customer_type
in relevance to total_spend, visit_count, age_group
from customer
display as tree
```

`analyze customer_type` means the class attribute is customer\_type (Loyal / Non-Loyal).

**3. Clustering: customer groups by purchasing behaviour**

```sql
mine clusters as customer_segments
in relevance to monthly_spend, visit_count
from customer
with number_of_clusters = 3
display as scatter_plot
```

**4. Outlier detection: possible fraud transactions**

```sql
mine outliers as suspicious_transactions
in relevance to amount, transaction_time, location
from card_transactions
where amount > 50000
```

### 13.4 Advantages of DMQL (slide 107)

- **User-friendly:** mining without deep programming knowledge.
- **Efficient:** the same query can be rerun to do the same job (repeatable).
- **Customizable:** constraints such as support/confidence thresholds can be set by the user.
- **Database integration:** works directly with SQL databases.

### 13.5 DMQL vs SQL (slide 108)

| Aspect | SQL | DMQL |
| --- | --- | --- |
| Purpose | Find and change data (retrieval) | Find patterns (discovery) |
| Output | Table rows | Rules, models, clusters, outliers |
| Key keywords | SELECT, INSERT, UPDATE | mine … as, in relevance to, with threshold |
| Determinism | The answer is always exact | Results depend on thresholds and the algorithm |
| Background knowledge | Not supported | Concept hierarchies through `use hierarchy` |
| Example | "How many orders in October?" | "Which products are bought together?" |

### 13.6 Common questions answered

**Question: Does DMQL actually run anywhere?**

DMQL was proposed by Han and colleagues and ran in their research system DBMiner. Today Microsoft's DMX (Data Mining Extensions), various SQL extensions or Python libraries are usually used instead. The course teaches DMQL because it shows the five primitives neatly in one query.

**Question: Can't mining be done with plain SQL?**

Partly. The support of one specific itemset can be counted in SQL with COUNT and GROUP BY. But searching all possible itemsets, learning a decision tree or building clusters is extremely hard and slow to write in SQL. So a separate mining language or mining engine is needed.

**Question: In an exam, in what order do I write a DMQL query?**

1) use database, 2) use hierarchy if needed, 3) mine … as …, 4) in relevance to …, 5) from … where …, 6) with … threshold = …, 7) display as …. Writing which primitive each line expresses next to it makes the answer complete.

**Question: Why the word analyze in a classification query?**

The class attribute is written after analyze, i.e. the column to be predicted (e.g. customer\_type). After in relevance to come the attributes used to make the prediction.

**Remember:** memorise DMQL's clauses against the five primitives: data (use/from/where), knowledge (mine …), background (use hierarchy), interest (with threshold), presentation (display as).

## Chapter 14: Data Mining System Architecture (slides 109–117)

A data mining system is made of several components that together fetch data, clean it, mine it, filter results and show them. The key design question: how tightly is the mining system tied (coupled) to the database or warehouse?

### 14.1 Four kinds of coupling (slides 109–110)

| Coupling | Meaning | Advantages / drawbacks |
| --- | --- | --- |
| No coupling | The mining system does not use the DB at all; it reads data from files and writes results to files | Simple, but gets none of the DB's indexing or query support; poor design |
| Loose coupling | Data is exported from the DB or warehouse by query; the mining engine runs separately | Flexible, but data has to be moved repeatedly; slow on large data |
| Semi-tight coupling | Some basic operations (sort, aggregate, some statistics) run inside the DB | Faster, moderately complex |
| Tight coupling | The mining system becomes part of the DB or warehouse, sharing indexes, execution and governance | Little data movement, most effective, but most complex |

Analogy: loose coupling = buying groceries at the market and cooking at home; tight coupling = a kitchen inside the market. The choice depends on the workload, where the data lives (data locality), its size (scale) and control (governance).

### 14.2 Main components (slides 111–115)

![Data rises from bottom to top; the knowledge base guides from the side](images/18-dm-system-architecture.png)

*Data rises from bottom to top; the knowledge base guides from the side (data mining system architecture · six components + knowledge base)*

| Component | Job | Examples |
| --- | --- | --- |
| Data sources (input layer) | Raw data | MySQL/Oracle DBs, OLAP warehouses, CSV/Excel, web logs, IoT sensors, social media |
| Data preprocessing | Fix missing values, noise, inconsistencies | Cleaning, integration, transformation, reduction |
| Database / warehouse server | Store and serve processed data efficiently | Fetch relevant data according to the user's request |
| Data mining engine (core) | Run algorithms to find patterns | Classification: SVM, Naïve Bayes; clustering: K-Means, DBSCAN, hierarchical; association: Apriori, FP-Growth; anomaly: Isolation Forest, LOF |
| Pattern evaluation | Filter and rank patterns with interestingness measures | Support and confidence for association; information gain for classification; silhouette score for clustering |
| GUI | Communicate with the user and show results | Bar/line/pie/scatter charts, decision tree and cluster pictures, custom query builder |

The **knowledge base** on the right of the picture is the store of background knowledge: concept hierarchies, user beliefs, interestingness thresholds. It guides the engine, the evaluation and the server.

How a query runs: the user asks in the GUI "which products sell together?" → the server provides cleaned transaction data → the engine runs Apriori → evaluation drops weak rules using support/confidence → the GUI shows the remaining rules in a table.

### 14.3 Kinds of data mining systems (slide 116)

| Kind | How it works | Where it fits |
| --- | --- | --- |
| Centralized | All components (processing, engine, evaluation, GUI) in one system | Small applications, structured data |
| Distributed | Data in many places (cloud, servers); the engine works in parallel | Big data, IoT, real-time analytics |
| Web-based and cloud | Components run in the cloud; users work through a web interface | Large-scale business intelligence and AI |

On the slide, the first line under cloud repeats the centralized sentence ("all components in one system"), probably a copy-paste slip. The table above gives the usual meaning; ask the teacher if needed.

### 14.4 Exercise answer: centralized, distributed or cloud? (slide 117)

**Situation:** an organisation has sensors in many places, but its internet connection is unreliable.

1. **Where should initial validation happen?** Near the sensors, i.e. at the **edge** (small local computers). Bad readings (e.g. a temperature of 300°C) are filtered there, so broken data does not need to be sent over the network.
2. **Which components benefit from distributed processing?** Each site's preprocessing and aggregation, and model training on all sites' huge historical data (in parallel in the cloud).
3. **What must keep running even when the network is down?** Local alerts (e.g. a machine overheating), local anomaly detection with the latest model, and **local buffering** (storing data and sending it to the cloud when the connection returns).

Solution: a hybrid design, with filtering and buffering at the edge + large-scale analysis in the cloud.

### 14.5 Common questions answered

**Question: Give an example of each of the four kinds of coupling.**

- No coupling: a Python script reads data from a CSV file, mines it and writes results back to a file; no database is used.
- Loose coupling: data is fetched from MySQL by query and analysed in separate mining software.
- Semi-tight coupling: sums, sorting and some statistics run inside the database; the rest in mining software.
- Tight coupling: the mining algorithm runs inside the database or warehouse, e.g. the database's own ML functions.

**Question: Are a knowledge base and a database the same?**

No. A database holds the core data (transactions, customers). A knowledge base holds knowledge about the data: concept hierarchies, user beliefs, interestingness thresholds, patterns found earlier. It guides the mining engine and pattern evaluation.

**Question: What does edge mean?**

A small computer placed near where the data is produced, e.g. a small server beside a factory machine. Bad readings are filtered and data is stored (buffered) there, so data is not lost even when the network is down.

**Question: What are the mining engine's algorithms (SVM, DBSCAN, LOF and so on)?**

Short meanings of each are in the glossary below. Exams usually only ask which algorithm suits which task: SVM and Naïve Bayes for classification, K-Means, DBSCAN and hierarchical for clustering, Apriori and FP-Growth for association, Isolation Forest and LOF for anomalies.

**Question: What is the problem with a centralized system?**

All work is on one machine, so it slows down as data grows, and if that machine stops the whole system stops. For small, structured data it is simple and cheap, but big data needs distributed or cloud systems.

**Remember:** four couplings = no, loose, semi-tight, tight; six components = sources, preprocessing, DB/DW server, mining engine, pattern evaluation, GUI (+ knowledge base).
## Chapter 15: Data Preprocessing, Why and What (Part 2: slides 1–14)

The course's second part (Part 2) starts here. The first question: what must be done to data before mining? Real data is almost never usable as it is: some cells are empty, some values are wrong, the same thing is written two ways. **Data preprocessing** means making data clean, consistent and useful before mining or training a model. The slide's key message: a sensible workflow is **diagnose → clean → transform → validate**, i.e. first find the problems, then clean, then reshape, and finally check.

### 15.1 Common problems in raw data (slide 3)

| Problem | Meaning | Example |
| --- | --- | --- |
| Missingness | No value | A customer's income cell is empty |
| Noise | Random errors or jitter | A sensor suddenly gave a wrong reading |
| Duplicates | The same entity more than once | The same student registered twice |
| Bias | Data does not properly represent the whole population | Only urban customers' data |
| Conflicts | Two different values for the same thing | Age 22 in one place, 23 in another |
| Leakage | The model gets information it should not have in future | Scaling done after looking at test data |
| Scale differences | Attributes have different units and ranges | Age 20–60, salary 12,000–98,000 |

Every preprocessing decision (which rows to drop, how to fill empty cells) changes how well the model will work on new data (**generalization**). So these are research-grade decisions that must be justified and written down.

### 15.2 Data mining is a pipeline, not just an algorithm (slide 4)

![Data mining is a pipeline: split first, then learn the preprocessing](images/19-preprocessing-pipeline.png)

*Data mining is a pipeline: split first, then learn the preprocessing (mining pipeline · 6 steps)*

1. **Data acquisition:** collect the data.
2. **Quality audit:** find where values are missing, wrong or duplicated.
3. **Split / validate:** divide the data into train, validation and test parts.
4. **Fit preprocessing:** learn means, scales and so on **from the train part only**.
5. **Train model:** train the model.
6. **Evaluate / deploy:** check once on the held-out test data, then use it.

Notice that the split (step 3) comes before learning the preprocessing (step 4). Why is explained in detail in the data leakage part of chapter 17.

### 15.3 Recall: data objects and attributes (slides 5–6)

Each **row of a table is an object** (record, tuple), and each **column is an attribute** (feature). E.g. in a tax table each row is a taxpayer and the columns are Refund, Marital Status, Taxable Income, Cheat.

| Attribute type | Example | Correct reading |
| --- | --- | --- |
| Nominal | District, device type | Only names/categories, no order |
| Ordinal | Low / Medium / High | Categories with an order |
| Numeric | Temperature, salary | Quantities (continuous or discrete) |
| Identifier | Student ID | Not a quantity, only for identification |

Knowing the type matters because each type must be treated differently. Averaging Student IDs is meaningless, and coding districts as 1, 2, 3 may make a model wrongly think "district 3 is three times district 1".

### 15.4 Dimensions of data quality (slide 7)

Whether data is "good" is measured from several sides:

| Dimension | Question | Bad example |
| --- | --- | --- |
| Accuracy | Is the value correct? | Age −5 |
| Completeness | Is any cell empty? | No income |
| Consistency | Is the same thing written the same way? | "CSE" vs "Computer Science" |
| Validity | Is the value in the allowed range/type? | CGPA 4.90 (maximum 4.00) |
| Timeliness | Is the data up to date enough? | An address from five years ago |
| Uniqueness | Does each entity appear only once? | The same student twice |
| Believability | Is the source trustworthy? | An unverified online form |
| Fitness for purpose | Is it suitable for the task? | Only old products' data for a sales forecast |

The first four are **technical** dimensions (is the data itself right), the last four **use-oriented** (is it right for the job we will use it for).

### 15.5 Why is data dirty? (slides 8–9)

- **Incomplete:** a question was "not applicable" at collection time; or something that did not seem important then became important in later analysis (e.g. old life insurance forms had no "do you smoke?" question); or cells were left out through human, hardware or software errors.
- **Noisy (wrong values):** faulty instruments, human or computer errors at data entry, errors in transmission.
- **Inconsistent:** when several sources are joined, addresses, phone numbers or spelling conventions differ. A **functional dependency** can also break: a salary was changed but the tax cell that depends on it was not updated.
- **Duplicate:** in the slide's example Jan Jansen has two almost identical rows, one with 10.000 and the other with 11.000. Then three questions: is it really a duplicate? Which is correct? Which do we keep?

### 15.6 Example: the problems in one table (slides 10–11)

| Tid | Refund | Marital Status | Taxable Income | Cheat |
| --- | --- | --- | --- | --- |
| 5 | No | Divorced | 10000K | Yes |
| 6 | No | NULL | 60K | No |
| 7 | Yes | Divorced | 220K | NULL |
| 9 | No | Married | 90K | No |
| 9 | No | Single | 90K | No |

- Tid 5's income of 10000K: **an error or a millionaire?** It cannot be deleted on sight; it must be checked.
- NULL in Tid 6 and 7: **missing values**.
- Tid 9 appears twice, once Married and once Single: **an inconsistent duplicate**.

**Exercise (slide 11): find the problems in a student table.**

| Student | Age | CGPA | Department | Status |
| --- | --- | --- | --- | --- |
| S01 | 22 | 3.70 | CSE | Active |
| S02 | — | 3.85 | Computer Science | Active |
| S03 | -5 | 4.90 | CSE | Active |
| S02 | 23 | 3.85 | CSE | Active |

Answer:

1. **Missing value:** S02's first row has no Age.
2. **Invalid value:** S03's Age is −5; an age cannot be negative.
3. **Out-of-range value:** S03's CGPA is 4.90; impossible on the usual 4.00 scale.
4. **Inconsistent representation:** "CSE" and "Computer Science" are the same department, written two ways.
5. **Duplicate entity:** S02 appears twice, with Age empty in one row and 23 in the other.

**Which need domain knowledge?** What the CGPA maximum is (a 4.00 or 5.00 scale), whether "Computer Science" and "CSE" are the same department, and what a reasonable age range for students is. These are decided by knowing the institution's rules, not by looking at the data.

### 15.7 Why is preprocessing essential? (slide 12)

No good mining results without good data: **garbage in, garbage out**. With duplicate or missing data, averages, counts and even decisions become misleading. In building a data warehouse, extraction, cleaning and transformation are the biggest part of the work: very laborious, needing experts who understand old (legacy) data, and needing data quality testing tools.

### 15.8 Major preprocessing tasks (slides 13–14)

| Task | What it does | Chapter |
| --- | --- | --- |
| Data cleaning | Fill empty cells, reduce noise, identify outliers, fix inconsistencies | 16 |
| Data integration | Join several databases, cubes or files | 15.5 (inconsistencies) |
| Data transformation | Normalization, aggregation, encoding | 17 |
| Data reduction | Nearly the same analysis on less data: dimensionality reduction, numerosity reduction, compression | 18 |
| Data discretization | Split numbers into ranges (e.g. age → young/middle-aged/old), build concept hierarchies | 16.6, 18 |

### 15.9 Common questions answered

**Question: Is preprocessing just deleting data?** No. Most of the time the work is fixing, filling or transforming. Deleting is a last resort, because information is lost and bias can creep in.

**Question: Are noise and outliers the same?** No. Noise is error or random jitter; an outlier is a value far from the others, which may be real (e.g. a genuine millionaire). Details in 16.5.

**Question: Should an identifier column go into the model?** Usually not. A column like Student ID expresses no quantity or kind, so the model can only memorise with it, not learn.

**Remember:** diagnose → clean → transform → validate. The 8 dimensions of data quality: accuracy, completeness, consistency, validity (technical); timeliness, uniqueness, believability, fitness for purpose (use-oriented). The 5 preprocessing tasks: cleaning, integration, transformation, reduction, discretization.

## Chapter 16: Data Cleaning (Part 2: slides 15–25)

According to Ralph Kimball, data cleaning is one of the three biggest problems in data warehousing, and one survey ranked it number one. Cleaning has four jobs: **fill empty cells, reduce noise by identifying outliers, fix inconsistent data, and remove redundancy introduced by integration.**

### 16.1 Why is data missing? (slide 16)

Many rows lack values for some attributes, e.g. customer income in sales data. Possible causes: broken equipment; deletion because it did not match other data; left blank through misunderstanding; not seeming important at the time; or no history of changes being kept. Many statistical functions do not run with empty cells, so the value may have to be estimated.

### 16.2 How to handle missing data (slide 17)

| Method | What it does | When it fits |
| --- | --- | --- |
| Deletion | Drop rows with blanks | Very few blanks, spread at random |
| Mean / median / mode | Insert the column's mean, median or most frequent value | Simple baseline; mean/median for numeric, mode for categories |
| Group-wise imputation | Insert the mean of the same group (e.g. students in the same department) | When groups are meaningful |
| Forward fill | Insert the previous time's value | Some time series (e.g. temperature) |
| Model-based / multiple imputation | Estimate with a model from other columns, repeated several times to measure uncertainty | Plenty of data, uncertainty matters |

**Cautions:**

- Do not put 0 into every empty numeric cell. An income of 0 and an unknown income are completely different things.
- **Never compute imputation means/medians from test data**, only from train.
- Report what percentage is missing and the likely reasons.

### 16.3 Example: mean or median? (slide 18)

Salaries (thousand taka): 20, 22, 24, 26, 108. One person's salary is missing; what do we insert?

- **Mean** = (20 + 22 + 24 + 26 + 108) / 5 = 200 / 5 = **40**
- **Median** = the middle of the sorted values = **24**

108 is abnormally large and pulled the mean up to 40, although four of the five are below 26. The median is not affected by extreme values, so here **the median is more robust (stable)**. Rule: use the median when data is skewed or has outliers, the mean when it is roughly evenly spread.

### 16.4 Being missing is information too: the missingness indicator (slide 19)

Sometimes a value being empty says something. E.g. loan applicants who did not write their income may be riskier. So a new column can be made: **M = 1 if the value is missing, else 0**. Fill the empty value with the median, and give the M column to the model too.

| Income (original) | Income (filled) | M |
| --- | --- | --- |
| 30 | 30 | 0 |
| — | 24 | 1 |
| 18 | 18 | 0 |

Caution: M can sometimes become a proxy for collection bias or sensitive information, e.g. people from one area skipping a form question more often. So think before using it.

### 16.5 Noise, errors and real outliers are different (slide 20)

| Observation | Likely cause | What to do |
| --- | --- | --- |
| Age = −5 | Wrong entry | Correct it or mark it missing |
| A purchase of one crore taka | Maybe a real outlier | Verify before deleting |
| A sudden jump in a sensor | Momentary noise or a real event | Look at the context |
| An extreme example of a class | An important rare event | Do not delete it automatically |

Key lesson: **unusual does not mean wrong.** In fraud detection the unusual transactions are exactly what you are looking for.

### 16.6 Ways to handle noisy data, and binning (slides 21–22)

Four ways: **binning** (sort, split and smooth), **regression** (smooth by fitting a function), **clustering** (form groups and spot values that fall outside them), and **combined computer and human inspection** (the computer flags suspicious values, a person checks them).

**Binning example.** Prices (dollars), sorted: 4, 8, 9, 15, 21, 21, 24, 25, 26, 28, 29, 34. There are 12 values, 4 per bin (**equal-frequency** or equal-depth binning):

![Binning: each value is replaced by its bin's mean or nearest boundary](images/20-binning.png)

*Binning: each value is replaced by its bin's mean or nearest boundary (smoothing by binning · 3 bins)*

- **By bin means:** bin 1's mean is (4 + 8 + 9 + 15) / 4 = 36 / 4 = 9, so all four become 9. Bin 2: 91 / 4 ≈ 23. Bin 3: 117 / 4 ≈ 29.
- **By bin medians:** the average of the middle two of four values. Bin 1: (8 + 9) / 2 = 8.5; bin 2: (21 + 24) / 2 = 22.5; bin 3: (28 + 29) / 2 = 28.5.
- **By bin boundaries:** each bin's min and max are its boundaries. Each value takes the boundary it is closer to. In bin 1 the boundaries are 4 and 15: 8 is 4 away from 4 and 7 from 15, so 8 → 4; 9 is 5 from 4 and 6 from 15, so 9 → 4. Result [4, 4, 4, 15]. Likewise bin 2: 24 → 25 (25 is closer); bin 3: 28 and 29 → 26.

**Equal-frequency vs equal-width:** in equal-frequency each bin holds the same number of values (the example above). In equal-width each bin covers the same range: splitting the 30 from 4 to 34 into three gives width 10, so the bins are [4, 14), [14, 24), [24, 34]. Equal-width is simple, but with outliers some bins are almost empty.

### 16.7 Spotting outliers with the IQR rule (slide 23)

The IQR (interquartile range) is the range of the middle 50% of the data. The rule:

![IQR = Q_3 - Q_1, \quad \mathrm{Lower} = Q_1 - 1.5\,IQR, \quad \mathrm{Upper} = Q_3 + 1.5\,IQR](images/formula-09.png)

Values outside the fences are possible outliers. Example: 10, 12, 13, 14, 15, 18, 40.

1. Median (middle value) = 14.
2. Lower half 10, 12, 13 → Q1 = 12. Upper half 15, 18, 40 → Q3 = 18 (median-of-halves rule).
3. IQR = 18 − 12 = 6.
4. Upper fence = 18 + 1.5 × 6 = 27; lower fence = 12 − 9 = 3.
5. 40 > 27, so 40 is a possible outlier.

![IQR rule: 40 crosses the upper fence of 27, so it is a possible outlier](images/21-iqr-rule.png)

*IQR rule: 40 crosses the upper fence of 27, so it is a possible outlier (IQR rule · on a number line)*

Next, check whether 40 is a wrong entry or a genuinely rare value. The IQR rule only raises suspicion; it does not decide.

### 16.8 Smoothing with regression or clustering (slide 24)

- **Regression smoothing:** a trend line (e.g. sales over time) is fitted to the data. Points far from the line have large **residuals** (actual − predicted); they may be noise or important exceptions. But the assumption that the data really behaves smoothly must be checked.
- **Cluster-assisted inspection:** splitting data into groups makes points outside the groups, or in very small groups, stand out. But a small cluster does not mean bad data, and density and feature scaling change the result.

### 16.9 Duplicate and inconsistent records (slide 25)

| Kind | Description | Example |
| --- | --- | --- |
| Exact duplicate | Identical rows | The same file imported twice |
| Near duplicate | Small differences in spelling, format, initials, ID or timestamp | "Md. Rahim" vs "Mohammad Rahim" |
| Conflicting duplicate | The same entity, but contradictory values | The same student aged 22 and 23 |

For conflicting duplicates there must be a **written rule for which source is correct (source-of-truth rule)**, e.g. "the registrar's office data takes priority". Use entity keys and audit logs; never delete blindly.

**Something to think about:** if the same customer buys the same product twice on the same day, is it a duplicate? Not necessarily; they may be two separate purchases. Transaction ID and time tell them apart.

### 16.10 Common questions answered

**Question: What is wrong with deleting every row with a blank?** Data shrinks, and if blanks are concentrated in a particular group (e.g. rural customers), the remaining data no longer represents the whole population, i.e. bias creeps in.

**Question: How many bins should I use?** There is no fixed rule. More bins mean less smoothing; fewer bins mean more smoothing but more information lost. Exam questions usually give the number of bins or their depth.

**Question: Are there other rules for finding quartiles?** Yes. Different software computes quartiles slightly differently, so on small data Q1 and Q3 can come out a little different. The slide uses the median-of-halves rule; in an exam, state which rule you use.

**Remember:** missing: delete, mean/median/mode, group-wise, forward fill, model-based; do not insert 0; statistics from train only. Median for skewed data. Binning: mean, median, boundary. IQR fences: Q1 − 1.5·IQR and Q3 + 1.5·IQR. Unusual does not mean wrong; check first.
## Chapter 17: Data Transformation and Data Leakage (Part 2: slides 26–34)

Even clean data often cannot go straight into a model: one column is 0–1, another 12,000–98,000; some columns are text (categories). **Transformation** brings data into a form the model can use. But done in the wrong order it causes **data leakage**, and the evaluation becomes false.

### 17.1 Kinds of transformation (slide 26)

| Operation | Why it is used | Caution |
| --- | --- | --- |
| Min–max scaling | Bring values into a fixed range (usually 0–1) | Outliers distort the range |
| Standardization (z-score) | Make the mean 0 and standard deviation 1 | Not robust on very heavy-tailed data |
| Encoding | Turn categories into numbers | Must not introduce a false order |
| Aggregation | Summarise repeated records (e.g. daily → monthly) | Fine time detail is lost |
| Feature construction | Build new meaningful features | Risk of target leakage |

**Why is scaling needed?** k-NN and SVM work with distances. If salary differences are in thousands and age differences in tens, salary decides almost the whole distance and age is almost ignored. Scaling puts every attribute on a range of equal importance.

### 17.2 Example: min–max normalization (slide 27)

![x' = \frac{x - \min}{\max - \min}](images/formula-10.png)

In the training data salaries range from 12,000 to 98,000 taka. For a new salary of 73,600:

x′ = (73,600 − 12,000) / (98,000 − 12,000) = 61,600 / 86,000 ≈ **0.7163**

Two important points: (1) min and max must come **from the training set only**. (2) Scaled values of new data can fall outside [0, 1], and that is not an error. E.g. for a new salary of 1,10,000, x′ = 98,000 / 86,000 ≈ 1.14.

### 17.3 Example: z-score standardization (slide 28)

![z = \frac{x - \mu}{\sigma}](images/formula-11.png)

Training mean μ = 54, standard deviation σ = 16, new value x = 73:

z = (73 − 54) / 16 = 19 / 16 = **1.1875**

Meaning: the value is about 1.19 standard deviations above the mean. A negative z means below the mean. Unlike min–max, z-scores are not confined to a fixed range; with extreme values z can be 4 or 5.

**Which one when?** When a fixed range is needed (e.g. image pixels 0–1), min–max. When mean-centred comparison is needed or there are outliers, z-score is usually better, because one extreme value changes min–max's whole range.

### 17.4 Encoding categorical features correctly (slide 29)

| Kind | Recommended method | Common mistake |
| --- | --- | --- |
| Nominal | One-hot encoding | Giving an arbitrary order (1, 2, 3) |
| Ordinal | Explicit order mapping (Low = 1, Medium = 2, High = 3) | Ignoring the order |
| High-cardinality ID | Check whether it is really useful, group it | A one-hot column for every unique ID |
| Target-based encoding | Fit out-of-fold | Using target means over the whole data |

**One-hot example.** Districts: Dhaka, Khulna, Sylhet. One column per district, with 1 where it applies:

| District | is\_Dhaka | is\_Khulna | is\_Sylhet |
| --- | --- | --- | --- |
| Dhaka | 1 | 0 | 0 |
| Sylhet | 0 | 0 | 1 |

This implies no district is "bigger" than another. **Target encoding** replaces each category with its target mean (e.g. each district's fraud rate). Taking this mean over the whole data puts each row's own answer into the mean, which is leakage. So it must be computed from other folds (out-of-fold).

### 17.5 Feature construction and aggregation (slide 30)

- From the purchase time (timestamp) → month, day of week, how long since the last purchase (recency), number of purchases.
- From sensor readings → rolling mean, previous value (lag), rate of change.
- From a customer's transactions → total spend, order rate.

**Rule:** every constructed feature **must be available at the moment of prediction.** A leakage example: using next month's total sales to predict today's demand. The training score will be superb, but in reality that information will not exist.

### 17.6 Data leakage: why evaluation becomes misleading (slide 31)

![Preprocessing before the split leaks test information into the model](images/22-data-leakage.png)

*Preprocessing before the split leaks test information into the model (data leakage · wrong vs right order)*

**Wrong order:** compute means, scales or feature selection on all the data → then split → model. The model then indirectly gets test information while learning (e.g. the test values went into the mean). So the test score looks better than reality.

**Right order:** split first → learn preprocessing from TRAIN only → apply that same, unchanged transform to validation/test.

Leakage often happens unnoticed, and **a high score by itself does not prove the model is right.**

### 17.7 Fit on train, only transform held-out data (slide 32)

1. Take the training data.
2. **Fit** the imputer and scaler (learn means, min, max and so on).
3. Fit the model.
4. Take the validation/test data.
5. Only **transform** it with the objects fitted earlier (no new learning).
6. Predict and evaluate.

Every learned preprocessing parameter belongs to one specific training fold.

### 17.8 The preprocessing pipeline in cross-validation (slide 33)

In cross-validation (chapter 23) the data is split into several folds. In each fold:

- Imputation and scaling parameters come only from that fold's training part.
- Feature selection and PCA are also fitted only inside the fold.
- These fitted transforms are applied to the fold's validation part.
- After choosing the best settings, refit on all the permitted training data, then evaluate **once** on untouched test data.

A **pipeline** binds preprocessing and the model together, so this rule is followed automatically in every fold and the work stays reproducible.

### 17.9 Splitting time-series data in time order (slide 34)

With time data (daily sales, share prices) the future must be predicted from the past. So:

- **Do not shuffle randomly.** Otherwise the model will predict the past after seeing future data.
- Split in order: the oldest part TRAIN, the next part VALIDATE, the newest part TEST.
- Use **expanding window** (the training part grows at each step) or **rolling origin** (a fixed-length window moves forward) evaluation.
- Imputation or smoothing must not use future values either (it must be causal); forward fill is fine, but filling today's empty cell with tomorrow's value is not.

### 17.10 Common questions answered

**Question: Does a decision tree need scaling?** Usually not, because a tree splits on thresholds of one feature at a time and does not compute distances. For k-NN, SVM and neural networks scaling is essential.

**Question: Why not use the test set's own min/max when scaling test data?** Then train and test would be measured on different yardsticks, and in reality a single new data point has no "own min/max". The training yardstick is used for everyone.

**Question: How can I suspect leakage?** If the score is unbelievably good, or one feature alone gives almost perfect predictions, check whether that feature is really available at prediction time and whether preprocessing happened after the split.

**Remember:** x′ = (x − min)/(max − min); z = (x − μ)/σ; parameters from train only. Nominal → one-hot, ordinal → order mapping. Split first, fit after. No shuffling for time series.

## Chapter 18: Data Reduction (Part 2: slides 35–36)

When a dataset is very large, analysis becomes slow and expensive. **Data reduction** means making the data smaller while keeping analysis results almost the same: **the same insight, less complexity.**

### 18.1 Ways to reduce (slide 35)

| Way | What it reduces | Example |
| --- | --- | --- |
| Feature selection | Number of attributes | Drop irrelevant columns (e.g. Student ID) |
| PCA / projection | Dimension of the feature space | Bring correlated columns onto fewer new axes |
| Sampling | Number of instances (rows) | A representative 10 thousand from 10 lakh rows |
| Histogram / aggregate | Detail of stored numbers | Monthly totals instead of every transaction |
| Compression | Space | Lossless (comes back exactly) or lossy (loses a little information) |

In slide 14's terms the first two are **dimensionality reduction**, sampling and histograms are **numerosity reduction**, and the last is **data compression**. **Discretization** (splitting numbers into ranges) and building **concept hierarchies** are also part of reduction, because keeping only "young, middle-aged, old" instead of 20, 21, 22 … 60 makes data much smaller.

### 18.2 Feature selection vs feature extraction (slide 36)

|  | Selection | Extraction |
| --- | --- | --- |
| What it does | Keeps a subset of the original columns | Builds a new representation from the original columns |
| Example | Keep 5 of 20 columns | 3 new axes from 20 columns with PCA |
| Interpretation | Original meaning kept ("age" is still age) | New axes can be hard to interpret |

**Three selection approaches:**

- **Filter:** measure each feature's value without a model, e.g. variance (drop it if almost every row has the same value), correlation with the target, mutual information.
- **Wrapper:** run a model to see which feature set gives better validation results, e.g. recursive feature elimination (repeatedly drop the least useful feature).
- **Embedded:** the model selects while learning, e.g. L1 regularization sets some weights to zero, or a tree's feature importance.

**The idea of PCA:** height in centimetres and in inches, two columns carrying almost the same information. PCA looks for new mutually perpendicular (orthogonal) axes along which the data's spread (variance) is largest. Here one axis captures almost all the information, so one column can be kept instead of two.

**Caution:** selection and PCA are learned too, so they must also be **fitted only on the training fold** (chapter 17).

### 18.3 Common questions answered

**Question: Does reduction lower accuracy?** Not always. Dropping irrelevant or noisy features often helps the model generalize better (less overfitting). But reducing too much loses needed information too.

**Question: What should I watch for in sampling?** The sample must represent the whole data. With rare classes use stratified sampling (taking from each class in proportion), otherwise rare classes may vanish from the sample.

**Remember:** dimensionality reduction (selection, PCA), numerosity reduction (sampling, histograms), compression. Selection = keep original columns (filter, wrapper, embedded); extraction = build new columns (PCA).

## Chapter 19: The Classification Framework and Methods (Part 2: slides 37–47)

Chapter 4 covered the core idea of classification. Here it is more formal: what the classification problem is mathematically, how a model is built and checked, and the strengths and weaknesses of each method.

### 19.1 Supervised vs unsupervised learning (slide 38)

|  | Supervised | Unsupervised |
| --- | --- | --- |
| Training data | (xᵢ, yᵢ): every example comes with the correct answer (label) | Only xᵢ, no labels |
| Tasks | Classification (predict a class), regression (predict a number) | Clustering (groups by similarity), reduction, association rules |
| Example | Is an email spam | Customer groups by buying style |

Simply put: in supervised learning a teacher gives the answers; in unsupervised learning you must find structure yourself.

### 19.2 Formal statement of the classification problem (slides 39–40)

Dataset D = {(xᵢ, yᵢ)}, where xᵢ ∈ ℝᵈ is a vector of d attributes and yᵢ belongs to a finite set of classes (e.g. {yes, no}). Goal: learn a function f(x) that gives the correct class even on **previously unseen** data (generalization).

- **x:** attribute, predictor, independent variable, input — different names for the same thing.
- **y:** class, response, dependent variable, output.

Three jobs must be kept separate: fitting the model, hyperparameter tuning (e.g. choosing k in k-NN), and the final evaluation. Beyond accuracy, think about class imbalance (one class very rare), the cost of errors, how trustworthy the probabilities are (calibration), and whether the data changes over time (distribution shift).

### 19.3 The two-step process: the tenure example (slides 41–44)

![Two steps: learn a rule from labelled data, then apply it to new data](images/23-classification-two-steps.png)

*Two steps: learn a rule from labelled data, then apply it to new data (the two steps of classification · tenure example)*

**Step 1: model construction (induction).** Training data:

| Name | Rank | Years | Tenured |
| --- | --- | --- | --- |
| Mike | Assistant Prof | 3 | no |
| Mary | Assistant Prof | 7 | yes |
| Bill | Professor | 2 | yes |
| Jim | Associate Prof | 7 | yes |
| Dave | Assistant Prof | 6 | no |
| Anne | Associate Prof | 3 | no |

The algorithm learned the rule: **IF rank = professor OR years > 6 THEN tenured = yes**. Check: Mary (7 > 6) yes, Bill (professor) yes, Jim (7 > 6) yes; the rest no. All six match.

**Step 2: model usage (deduction).** Measure accuracy on test data held out in advance:

| Name | Rank | Years | Actual | Rule's answer | Right? |
| --- | --- | --- | --- | --- | --- |
| Tom | Assistant Prof | 2 | no | no | ✓ |
| Merlisa | Associate Prof | 7 | no | yes | ✗ |
| George | Professor | 5 | yes | yes | ✓ |
| Joseph | Assistant Prof | 7 | yes | yes | ✓ |

Accuracy = 3/4 = **75%**. If accuracy is acceptable, use it on new data: Jeff (Professor, 4 years) → rank = professor, so **tenured = yes**.

**Why a separate test set?** Measuring on training data shows only what the model memorised, so accuracy looks high and overfitting goes unnoticed.

### 19.4 Choosing a classifier responsibly (slide 45)

The slide's question: 3,000 records, 80 numeric predictors, the positive class only 5%. What do you do?

- **Split:** a stratified split (5% positives kept in each of train/validation/test), or stratified k-fold cross-validation. 5% of 3,000 is only 150 positives, so a random split could leave very few in some part.
- **Metric:** not accuracy (calling everyone negative gives 95%!). Precision, recall, F1, PR-AUC (chapter 23).
- **Preprocessing for k-NN or SVM:** both depend on distances or dot products, so scaling (standardization) is essential; fill missing values; with 80 features consider feature selection or PCA. All inside the training folds.
- **Baseline:** compare first with simple models: always predicting the majority class (majority classifier), logistic regression, a small decision tree. If a complex model is not better than these even after tuning, it is pointless.

### 19.5 Main classification methods (slide 46)

| Method | Core principle | Caution |
| --- | --- | --- |
| Decision tree | Split data repeatedly by asking questions (rule-based recursive splitting) | Unstable: a small change in data changes the tree (high variance) |
| k-NN | Vote of the k nearest neighbours | Sensitive to scale and number of features |
| Naive Bayes | Assumes features are independent given the class | This assumption is often not fully true |
| Random Forest | Many trees, each on a different sample and features (bagging), then a vote | Large model, hard to explain |
| SVM | The boundary with the widest margin | Choosing scaling, C and the kernel is essential |

SVM is covered in detail in the next three chapters.

### 19.6 Generalization and overfitting (slide 47)

- The more flexible a model, the lower its training error usually gets.
- But after a point validation error starts to rise, because the model is memorising the data's accidental features (noise). This is **overfitting**.
- Remedies: regularization (forcing the model to stay simple), fewer features, and more independent data.
- **A test set used repeatedly to choose models is no longer a test set**; it becomes another validation set, and its score is optimistic (too high).

Analogy: a student who memorises only last year's answers scores 100 on those questions but cannot answer new ones.

### 19.7 Common questions answered

**Question: What do induction and deduction mean here?**
Induction means learning a general rule from specific examples (step 1). Deduction means applying the general rule to a specific new case (step 2).

**Question: What is the difference between a validation set and a test set?** The validation set is used to choose settings (which model, which k). The test set is used only once at the end, for the final evaluation. Merging the two biases the evaluation.

**Question: Is Merlisa's error a failure of the model?**
Yes, it is a misclassification. In the training data years > 6 was always yes, but in reality that is not always true. This is exactly why checking on separate test data is needed.

**Remember:** supervised = labels exist; unsupervised = none. Classification = model construction (training) + model usage (test, then new data). Keep the test set independent. On imbalanced data use stratified splits and baselines, not accuracy.
## Chapter 20: Support Vector Machine (1): Hyperplane, Margin and Support Vectors (Part 2: slides 48–67)

A **support vector machine (SVM)** is a classifier that draws the safest possible boundary between two classes. According to the slides it is theoretically elegant, computationally efficient and effective on many large real problems (an error of only 1.1% in one handwriting recognition test), and with kernels it solves complex problems with simple computation.

### 20.1 Linearly separable vs non-separable data (slides 49–50)

- **Linearly separable:** a straight line (or a plane in higher dimensions) separates the two classes completely.
- **Linearly non-separable:** no straight line separates them completely, e.g. one class inside a circle and the other outside.
- A **linear classifier** splits with a straight line; a **non-linear classifier** with a curved boundary.

SVM is developed first for the separable case (this chapter and the next), then extended to noise (soft margin) and non-linear cases (kernels) (chapter 22).

### 20.2 The equation of a hyperplane (slides 51–52)

![w^{T}x + b = 0](images/formula-12.png)

- **w** = the weight vector (a list of numbers), which sets the boundary's direction; it is perpendicular to the line.
- **b** = the bias or constant, which shifts the line away from the origin.
- In two dimensions this is a straight line: w₁x₁ + w₂x₂ + b = 0. In three it is a plane, and in more a **hyperplane**.

**The slide's example:** the line passes through (0, 3) and (2, 0). Slope = (0 − 3)/(2 − 0) = −3/2, so y = −(3/2)x + 3, i.e. 2y = −3x + 6, or **3x + 2y − 6 = 0**. Here w = (3, 2), b = −6.

### 20.3 The decision function: which side did it fall on? (slides 53–57)

![f(x) = w^{T}x + b, \qquad \hat{y} = \mathrm{sign}(f(x))](images/formula-13.png)

f(x) > 0 means one class (+1), f(x) < 0 the other (−1). For the line above: point (2, 2) → 3·2 + 2·2 − 6 = 4 > 0, so +1. Point (0, 0) → −6 < 0, so −1.

**But which line?** For separable data countless lines can separate the two classes (slides 54–57). All give zero errors on the training data, but if a line passes right next to one class's points, new points will easily fall on the wrong side. SVM's answer: the **maximum marginal hyperplane (MMH)**, the line with the most empty space on both sides.

### 20.4 Support vectors and the margin (slides 58–62)

![SVM picks the hyperplane with the widest margin; the points on the margin are the support vectors](images/24-svm-margin.png)

*SVM picks the hyperplane with the widest margin; the points on the margin are the support vectors (SVM hyperplane, margin and support vectors)*

- **Support vectors:** the training points closest to the boundary. They are the hardest points (hardest to classify), and they "hold up" (support) the boundary. Moving or deleting other points does not change the line, but moving one support vector does.
- **Margin (M):** the width of the empty street between the two classes.
- The two edges: **wᵀx + b = +1** on the positive side and **wᵀx + b = −1** on the negative side. Support vectors lie exactly on these lines; the other points lie beyond them.
- The geometric idea (slides 60–61): build the convex hull of each class (the smallest convex shape enclosing all its points) and find their two closest points c and d; the best line is the perpendicular bisector of the segment c–d, in the direction w = d − c.
- For non-linear data SVM sends the data into higher dimensions and looks for a linear boundary there; in a high enough dimension two classes can always be separated by a hyperplane (chapter 22).

### 20.5 Computing the margin width (slides 63–67)

The distance from a point x₀ to the hyperplane = |wᵀx₀ + b| / ‖w‖. At a support vector |wᵀx + b| = 1, so the distance on each side is d₊ = d₋ = 1/‖w‖. In total:

![M = d_{+} + d_{-} = \frac{2}{\lVert w \rVert}](images/formula-14.png)

**The slide's example:** w = (3, 4). ‖w‖ = √(3² + 4²) = √25 = 5. M = 2/5 = **0.4**.

**Why is a wide margin good?** A wide margin → better generalization on new data → less overfitting. A narrow margin → risk of falling into the wrong class with the slightest shift. M = 2/‖w‖, so **widening the margin means shrinking ‖w‖**. This relation is the basis of the next chapter's optimization. And the margin is decided by the support vectors alone; other points can be ignored.

### 20.6 Common questions answered

**Question: Why ±1 and not another number?** Multiplying w and b by the same number leaves the line unchanged. So we choose the scale ourselves so that wᵀx + b is exactly ±1 at the support vectors. It is only a convention for convenience.

**Question: How many support vectors are there?** At least one from each class; usually a small fraction of all the data. This is why the final SVM model is compact.

**Question: Why do you say w is perpendicular to the line?** For any two points x\_a, x\_b on the line, wᵀx\_a + b = wᵀx\_b + b = 0, so wᵀ(x\_a − x\_b) = 0. That means w is perpendicular to every direction along the line.

**Remember:** hyperplane wᵀx + b = 0; f(x) = sign(wᵀx + b). The margin's two edges are wᵀx + b = ±1. M = 2/‖w‖. Support vectors = the points closest to the boundary; they decide the line.

## Chapter 21: Support Vector Machine (2): Optimization, Lagrangian and Dual (Part 2: slides 68–89)

Last chapter showed: the margin must be made as wide as possible while classifying correctly. This chapter writes that as a mathematical problem and solves it step by step.

### 21.1 Writing the problem (slides 68–69)

Data {x₁, …, xₙ}, labels yᵢ ∈ {+1, −1}. The condition that every point is on the right side and outside the margin: yᵢ(wᵀxᵢ + b) ≥ 1. (If yᵢ = +1, wᵀxᵢ + b ≥ 1; if yᵢ = −1, wᵀxᵢ + b ≤ −1; both in one condition.)

Maximising the margin 2/‖w‖ means minimising ‖w‖; for convenience we take ½‖w‖²:

![\min_{w,b} \; \tfrac{1}{2}\lVert w \rVert^{2} \quad \text{subject to} \quad 1 - y_i(w^{T}x_i + b) \le 0, \; i = 1,\dots,n](images/formula-15.png)

This is a **constrained optimization** problem.

### 21.2 What is constrained optimization? (slides 70–71)

**Optimization** means finding the best solution, e.g. spending as little as possible at the market. **Constrained** means with conditions: cut spending, but you must buy everything needed and stay within a 50-dollar budget. The general form:

![\min_x f(x) \quad \text{s.t.} \quad h_i(x) \le 0 \;(i=1..m), \quad k_i(x) = 0 \;(i=1..l)](images/formula-16.png)

- f(x): what we want to minimise (market spending).
- hᵢ(x) ≤ 0: inequality constraints (budget limit).
- kᵢ(x) = 0: equality constraints (exactly 2 kg of rice must be bought).

### 21.3 The Lagrangian (slides 72–75)

The constraints are joined to the objective to build one function:

![L(x,\lambda,\mu) = f(x) + \sum_{i=1}^{m} \lambda_i h_i(x) + \sum_{i=1}^{l} \mu_i k_i(x), \quad \lambda_i \ge 0](images/formula-17.png)

λᵢ and μᵢ are **Lagrange multipliers**. Think of them as "fines" for breaking constraints: breaking a constraint raises L. If a constraint is active (stuck exactly at its limit), its multiplier is non-zero; if it is slack (inside the limit), its multiplier is zero.

**The slide's example (study time):** a student wants to minimise stress f(x), where x = study hours per week. Constraints: must study at least 10 hours → h₁ = 10 − x ≤ 0; must attend exactly 3 classes → k₁ = c − 3 = 0.

L(x, c, λ, μ) = f(x) + λ(10 − x) + μ(c − 3)

- ∂L/∂x = f′(x) − λ = 0 → λ = f′(x): at the optimum, how much stress rises with extra study hours equals the multiplier λ.
- ∂L/∂c = μ = 0 (f has no c here); but the condition c = 3 must still be met.
- If studying more raises stress, studying as little as possible is best, but going below 10 is not allowed. So the constraint is active, **x = 10 hours**, and λ > 0. If x were > 10, the constraint would be slack and λ = 0.

### 21.4 The Lagrange dual and duality (slides 76–80)

A hard problem can be viewed as two related problems: the **primal** (the original problem) and the **dual** (a transformed problem). The dual function:

![g(\lambda,\mu) = \inf_{x} L(x,\lambda,\mu)](images/formula-18.png)

i.e. the minimum value of L (over x) for given λ, μ.

- **Primal:** p\* = min\_x max\_{λ,μ} L — decide x first, then arrange the fines.
- **Dual:** d\* = max\_{λ,μ} min\_x L — choose the fines first, then the best x.
- **Weak duality (always true):** g(λ, μ) ≤ p\*, so d\* ≤ p\*. The dual always gives a lower bound on the original answer. In the student example: the dual gives an estimate "the minimum stress will be at least this much", which is never more than the real minimum stress.
- **Strong duality (under some conditions):** for convex problems satisfying Slater's condition (there is at least one point that meets the constraints strictly), p\* = d\*. Then solving the dual gives exactly the answer.

SVM's problem is convex (quadratic objective, linear constraints), so strong duality holds, and solving the dual is often easier.

### 21.5 From primal to dual in SVM (slides 81–85)

![Primal to dual, then w and b from α: the whole path of SVM training](images/25-svm-primal-dual.png)

*Primal to dual, then w and b from α: the whole path of SVM training (primal to dual · 7 steps)*

**Step 1, Lagrangian:** objective f = ½‖w‖², constraints gᵢ = 1 − yᵢ(wᵀxᵢ + b) ≤ 0, multipliers αᵢ ≥ 0:

![L = \tfrac{1}{2}w^{T}w + \sum_{i=1}^{n} \alpha_i \left(1 - y_i(w^{T}x_i + b)\right)](images/formula-19.png)

**Step 2, derivatives to zero:**

- With respect to w: w − Σ αᵢyᵢxᵢ = 0 → **w = Σ αᵢyᵢxᵢ**
- With respect to b: **Σ αᵢyᵢ = 0**

**Step 3, substitute:** putting w = Σαᵢyᵢxᵢ back into L, the b term vanishes because Σαᵢyᵢ = 0, leaving only α:

![\max_{\alpha} \; \sum_{i=1}^{n} \alpha_i - \tfrac{1}{2}\sum_{i=1}^{n}\sum_{j=1}^{n} \alpha_i \alpha_j y_i y_j x_i^{T}x_j \quad \text{s.t.} \quad \alpha_i \ge 0, \; \sum_{i=1}^{n} \alpha_i y_i = 0](images/formula-20.png)

This is the **dual problem**, and it is maximised. Knowing all α gives w.

### 21.6 Quadratic programming, KKT and finding w, b (slides 86–89)

- The dual's objective is quadratic (αᵢαⱼ terms) and its constraints linear, so it is a **quadratic programming (QP)** problem. General form: minimise ½xᵀQx + cᵀx subject to Ax ≤ b. Its global solution can always be found, and ready-made QP solvers exist.
- The **KKT (Karush-Kuhn-Tucker) condition** says: αᵢ [yᵢ(wᵀxᵢ + b) − 1] = 0. So either αᵢ = 0 or the point lies exactly on a margin line (yᵢ(wᵀxᵢ + b) = 1). **The points with αᵢ > 0 are the support vectors**; all others have αᵢ = 0.
- **w = Σ αᵢyᵢxᵢ**, and the sum really runs only over the support vectors.
- **b = yₖ − wᵀxₖ**, from any support vector k (αₖ > 0).
- New point: **f(x) = Σ αᵢyᵢ xᵢᵀx + b**; the sign gives the class.

### 21.7 A complete worked example

Two points: x₁ = (1, 1), y₁ = −1; x₂ = (3, 3), y₂ = +1.

1. Σαᵢyᵢ = 0 → −α₁ + α₂ = 0 → α₁ = α₂ = α.
2. Both points are support vectors (one point per class). w = α(+1)(3, 3) + α(−1)(1, 1) = α(2, 2).
3. Margin conditions: wᵀx₂ + b = +1 and wᵀx₁ + b = −1. Subtracting gives wᵀ(x₂ − x₁) = 2 → α(2, 2)·(2, 2) = 8α = 2 → **α = 0.25**.
4. **w = (0.5, 0.5)**. b = y₂ − wᵀx₂ = 1 − (1.5 + 1.5) = **−2**.
5. ‖w‖ = √(0.25 + 0.25) ≈ 0.707; **M = 2/0.707 ≈ 2.83**, which equals the distance between the two points √8 ≈ 2.83, exactly as it should.
6. New point (4, 1): f = 0.5·4 + 0.5·1 − 2 = 0.5 > 0 → **+1**. Point (2, 2): f = 0, exactly on the boundary.

### 21.8 Common questions answered

**Question: Why solve the dual instead of the primal directly?** Three reasons: (1) the dual's constraints are simple (αᵢ ≥ 0 and one equation); (2) most α come out zero in the solution, so the support vectors appear automatically; (3) in the dual the data appears only as dot products xᵢᵀxⱼ, which makes the kernel trick possible (chapter 22).

**Question: Why ½‖w‖² and not ‖w‖?** Both have the same minimum point, but the square without the square root is smooth and easy to differentiate, and the ½ cancels the 2 in the derivative.

**Question: What is the simple meaning of a Lagrange multiplier?** A measure of how much the objective would improve if the constraint were loosened a little. If the constraint does not bind (slack), the measure is zero.

**Remember:** primal: min ½‖w‖², s.t. yᵢ(wᵀxᵢ + b) ≥ 1. Lagrangian → ∂/∂w: w = Σαᵢyᵢxᵢ; ∂/∂b: Σαᵢyᵢ = 0. Dual: max Σαᵢ − ½ΣΣαᵢαⱼyᵢyⱼxᵢᵀxⱼ, αᵢ ≥ 0. QP. KKT: αᵢ > 0 ⇔ support vector. b = yₖ − wᵀxₖ. Weak duality: d\* ≤ p\*; strong: d\* = p\*.

## Chapter 22: Support Vector Machine (3): Soft Margin and Kernels (Part 2: slides 90–109)

So far we assumed the two classes separate completely along a straight line. In reality there are two problems: (1) some noisy or mislabelled points sit inside the other class; (2) the boundary really is curved. The first is solved by the **soft margin**, the second by **kernels**.

### 22.1 With noise, the hard margin is in trouble (slide 90)

A **hard margin** means every training point must be on the right side and outside the margin; not a single error is allowed. With just one mislabelled point, either no solution exists or the line bends for that one point and the margin becomes very narrow. This is **overfitting**: memorising noise.

### 22.2 Slack variables and the soft margin (slides 91–92)

Each point gets a **slack variable ξᵢ ≥ 0**, meaning "how much rule-breaking is allowed". The constraints loosen, but each violation must pay a fine:

![\min_{w,b,\xi} \; \tfrac{1}{2}w^{T}w + C\sum_{i}\xi_i \quad \text{s.t.} \quad y_i(w^{T}x_i + b) \ge 1 - \xi_i, \; \xi_i \ge 0](images/formula-21.png)

| Value of ξᵢ | Position of the point |
| --- | --- |
| ξᵢ = 0 | Right side, outside or exactly on the margin (no fine) |
| 0 < ξᵢ ≤ 1 | Right side, but inside the margin |
| ξᵢ > 1 | Wrong side, i.e. misclassified |

**What does C do?** C is the price of errors, the lever that controls overfitting:

|  | Large C | Small C |
| --- | --- | --- |
| Attitude to errors | Strict, almost a hard margin | Tolerant |
| Margin | Narrow | Wide |
| Training error | Low | High |
| Risk | Overfitting | Underfitting |

### 22.3 The soft-margin dual (slide 93)

![\max_{\alpha} \sum_i \alpha_i - \tfrac{1}{2}\sum_i\sum_j \alpha_i\alpha_j y_i y_j x_i^{T}x_j \quad \text{s.t.} \quad \sum_i \alpha_i y_i = 0, \; 0 \le \alpha_i \le C](images/formula-22.png)

The only difference from the hard-margin dual: **an upper bound C on αᵢ**. The slack variables ξᵢ and their multipliers do not appear in the dual at all. As before, the points with αᵢ > 0 are the support vectors, w = Σαᵢyᵢxᵢ, and f(x) = Σαᵢyᵢxᵢᵀx + b. Classification does not even need w or b separately; it runs directly on this formula.

### 22.4 Linear SVM at a glance (slide 94)

- The classifier is a separating hyperplane.
- The most "important" training points are the support vectors; they decide the hyperplane.
- The QP algorithm finds which points have non-zero αᵢ, i.e. which are support vectors.
- In the dual and in the solution, training points appear **only as inner products xᵢᵀxⱼ**. This observation is the key to the next part.

### 22.5 Non-linear boundaries: go to higher dimensions (slides 95–99)

The core idea: taking the original feature space into a higher-dimensional space with a mapping **Φ: x → φ(x)** often makes the classes linearly separable there.

![Not separable in one dimension; lifting to φ(x) = (x, x²) makes one straight line enough](images/26-kernel-mapping.png)

*Not separable in one dimension; lifting to φ(x) = (x, x²) makes one straight line enough (mapping to higher dimensions · 1-D to 2-D)*

**The example on slide 96:** in one dimension one class is in the middle and the other on both sides. No single point (threshold) splits them. Taking them to two dimensions with φ(x) = (x, x²), the middle points have small x² and the side points large x², so one horizontal line (x² = constant) is enough.

**The example on slide 99:** x₁ = 0, x₂ = 1, x₃ = 2, where 1 in the middle is one class and 0 and 2 the other. They do not separate in ℝ¹. Mapping to ℝ³ with φ(x) = (x², √2·x, 1): 0 → (0, 0, 1), 1 → (1, √2, 1), 2 → (4, 2√2, 1). Now subtracting √2 times the second coordinate from the first gives x² − 2x: 0 → 0, 1 → −1, 2 → 0. With a threshold of −0.5, 1 is on one side and 0 and 2 on the other. In the new space this is a linear function, so **it is now separable**.

### 22.6 The classification problem in feature space (slides 100–103)

Replacing every xᵢ with φ(xᵢ) makes all the earlier formulas work:

![\min_{w,b,\xi} \; \tfrac{1}{2}w^{T}w + C\sum_i \xi_i \quad \text{s.t.} \quad y_i(w^{T}\phi(x_i) + b) \ge 1 - \xi_i, \; \xi_i \ge 0](images/formula-23.png)

Even in higher dimensions some data may not separate completely, so the soft margin (ξ, C) stays here too. Two questions: how do we choose φ? And if φ(x) has a huge (even infinite) dimension, how do we compute?

### 22.7 The kernel trick (slide 104)

In the dual the data appears only as φ(xᵢ)ᵀφ(xⱼ). So instead of building φ separately, we take a function that gives this dot product directly:

![K(x_i, x_j) = \phi(x_i)^{T}\phi(x_j)](images/formula-24.png)

This is the **kernel trick**: getting high-dimensional dot products without going to the high dimension.

**The slide's example:** for 2-D vectors x = [x₁, x₂], K(xᵢ, xⱼ) = (1 + xᵢᵀxⱼ)². Expanding it shows that it equals the dot product of φ(x) = [1, x₁², √2x₁x₂, x₂², √2x₁, √2x₂] (6 dimensions).

**Check with numbers:** x = (1, 2), z = (3, 1).

- With the kernel: xᵀz = 3 + 2 = 5, so K = (1 + 5)² = **36**.
- With φ: φ(x) = [1, 1, 2√2, 4, √2, 2√2], φ(z) = [1, 9, 3√2, 1, 3√2, √2]. Dot product = 1 + 9 + 12 + 4 + 6 + 4 = **36**.

The same answer, but the kernel took two small multiplications and one square; the 6-dimensional vectors never had to be built.

### 22.8 The non-linear SVM dual (slides 105–106)

![\max_{\alpha} \sum_i \alpha_i - \tfrac{1}{2}\sum_i\sum_j \alpha_i\alpha_j y_i y_j K(x_i, x_j), \quad f(x) = \sum_i \alpha_i y_i K(x_i, x) + b](images/formula-25.png)

The constraints are as before (Σαᵢyᵢ = 0, 0 ≤ αᵢ ≤ C). **Going from linear to non-linear needs no change in the algorithm; just put K(xᵢ, xⱼ) in place of the dot product xᵢᵀxⱼ.** The QP solver stays the same.

### 22.9 Common kernels (slide 107)

| Kernel | Formula | When it is useful |
| --- | --- | --- |
| Linear | K(x, z) = xᵀz | Sparse data with many features (e.g. text) |
| Polynomial | K = (γxᵀz + r)ᵈ | Capturing interactions between features |
| RBF / Gaussian | K = exp(−γ‖x − z‖²) | Smooth curved boundaries; the most common default |
| Sigmoid | K = tanh(γxᵀz + r) | Not a valid kernel for some parameters; use with care |

The meaning of RBF: if two points are close, K is about 1; if far, about 0. So it is a "measure of similarity".

### 22.10 The two RBF parameters: C and γ (slide 108)

| Parameter | What it controls | When large | When small |
| --- | --- | --- | --- |
| C | The fine for errors: fit vs margin | Complex, wiggly boundary | Smooth, wide margin |
| γ | How far each point's influence reaches | Very local influence, small islands around each point (overfitting) | Broad influence, smooth boundary (risk of underfitting) |

C and γ must be tuned **inside cross-validation** (e.g. a grid search: C ∈ {0.1, 1, 10, 100}, γ ∈ {0.01, 0.1, 1}). And numeric predictors must be scaled first, because RBF works with distances.

### 22.11 Strengths and limitations of SVM (slide 109)

- **Strengths:** a clear margin-based objective, a global solution, flexible kernels, very good on medium-sized data.
- **Challenges:** scaling is essential, kernel/C/γ need tuning, hard to explain, slow for huge n.
- Kernel SVM's prediction cost depends on the number of support vectors (for each new point K is computed with every support vector).
- Which model to use should be decided by the data, the goal and measured validation results.

### 22.12 Common questions answered

**Question: Do support vectors change with a soft margin?** Yes. Points on or inside the margin, and even on the wrong side, get αᵢ > 0; all of them are support vectors. Those with αᵢ = C are inside the margin or on the wrong side.

**Question: Can a kernel be built without knowing φ?** Yes. There is a mathematical condition for a valid kernel (Mercer's condition: K's matrix is always positive semi-definite). If it holds, some φ exists, even if we do not know it. RBF's φ is actually infinite-dimensional, yet computing K is easy.

**Question: Linear or RBF, which should I try first?** With many features and sparse data (e.g. text), linear. Otherwise RBF is the usual start, but compare with cross-validation.

**Remember:** soft margin: ½‖w‖² + CΣξᵢ, constraint yᵢ(wᵀxᵢ + b) ≥ 1 − ξᵢ. In the dual 0 ≤ αᵢ ≤ C. Large C = narrow margin, overfitting risk. Kernel trick: K(xᵢ, xⱼ) = φ(xᵢ)ᵀφ(xⱼ); put K in place of the dot product. RBF: exp(−γ‖x − z‖²); large γ = local, overfitting risk.
## Chapter 23: Evaluating Classifiers (Part 2: slides 110–115)

After building a model the question is: how good is it? Answering it needs (1) measuring with a proper data split, and (2) choosing a metric that fits the question. The core rule: **measure accuracy on a validation or test set, not on the training set.**

### 23.1 Ways to measure accuracy (slide 110)

| Method | How | Comment |
| --- | --- | --- |
| Holdout | Split the data once, e.g. 2/3 train, 1/3 test | Simple, but depends on the luck of one split |
| Random subsampling | Holdout k times, each with a new random split, averaging the results | More stable than holdout |
| Cross-validation | k-fold, detailed below | The most common |
| Bootstrap | Draw n samples with replacement for the training set; rows never drawn form the test set | Useful on small data; on average about 63.2% of unique rows reach training |

To compare two classifiers: **confidence intervals** (the uncertainty range of a result), **cost-benefit analysis** (what each error costs), and **ROC curves**.

### 23.2 k-fold cross-validation and leave-one-out (slide 111)

![5-fold cross-validation: each fold is the test set once](images/27-k-fold-cv.png)

*5-fold cross-validation: each fold is the test set once (5-fold cross-validation)*

1. Randomly split the data into k roughly equal, disjoint parts (D₁ … Dₖ).
2. In round i, Dᵢ is the test set and the other k − 1 parts are training.
3. Run k times and average the results. Every row is tested exactly once.

**k = 10 is the most common.** Keeping the class proportions in every fold is called **stratified** k-fold.

**Leave-one-out (LOOCV):** k = N. Each time a single row is the test set and the other N − 1 are training, run N times and averaged. When: the data is very small, training on all the data matters, and reducing bias matters more than computing cost.

### 23.3 Confusion matrix (slide 112)

| Actual \\ Predicted | Predicted Yes | Predicted No |
| --- | --- | --- |
| Actual Yes | True Positive (TP) ✓ | False Negative (FN) ✗ |
| Actual No | False Positive (FP) ✗ | True Negative (TN) ✓ |

**The slide's example (buy\_computer, total 10,000):**

| Actual \\ Predicted | yes | no | Total |
| --- | --- | --- | --- |
| yes | 6954 | 46 | 7000 |
| no | 412 | 2588 | 3000 |
| Total | 7366 | 2634 | 10000 |

Accuracy = (6954 + 2588) / 10000 = 95.42%. Recall for the yes class = 6954 / 7000 ≈ 99.3%; for the no class (specificity) = 2588 / 3000 ≈ 86.3%. Notice that although overall accuracy is good, the model is weak on the no class.

### 23.4 Computing classification metrics (slide 113)

![\mathrm{Precision} = \frac{TP}{TP+FP}, \quad \mathrm{Recall} = \frac{TP}{TP+FN}, \quad F_1 = \frac{2 \cdot P \cdot R}{P + R}](images/formula-26.png)

![Confusion matrix: correct answers on the diagonal, errors in the other two cells](images/28-confusion-matrix.png)

*Confusion matrix: correct answers on the diagonal, errors in the other two cells (confusion matrix · TP 36, FN 14, FP 9, TN 141)*

TP = 36, FN = 14, FP = 9, TN = 141 (total 200):

1. Accuracy = (36 + 141) / 200 = **88.5%**
2. Precision = 36 / (36 + 9) = **80%**
3. Recall (sensitivity) = 36 / (36 + 14) = **72%**
4. Specificity = 141 / (141 + 9) = **94%**
5. F1 = 2 × 0.80 × 0.72 / (0.80 + 0.72) = 1.152 / 1.52 ≈ **75.8%**

| Metric | Question it answers | When it matters most |
| --- | --- | --- |
| Precision | "When it says yes, how often is it really yes?" | False alarms are costly (e.g. losing an important email to a spam filter) |
| Recall | "How many of the real yeses did we catch?" | Misses are costly (e.g. catching disease or fraud) |
| Specificity | "How many of the real nos did we correctly call no?" | Avoiding calling healthy people ill |
| F1 | Balance of precision and recall (harmonic mean) | Both are needed and classes are unequal |

### 23.5 Different metrics, different questions (slide 114)

- **ROC curve:** plot TPR (= recall) against FPR (= FP/(FP + TN)) while varying the threshold. **ROC-AUC** is the area under the curve: 0.5 = random guessing, 1.0 = perfect. It tells how well the model ranks positives above negatives, across all thresholds.
- **PR-AUC** (area under the precision-recall curve): more informative than ROC-AUC when positives are rare, because the huge TN count makes FPR look small.
- **Precision and recall at a chosen threshold:** in practice one threshold must be picked; threshold-independent AUC does not make that decision.
- **Cost-based measures:** evaluation using the real costs of FP and FN.
- **Calibration:** when the model says 70% probability, whether such cases really are yes about 70% of the time.

### 23.6 Why accuracy misleads on rare events (slide 115)

10,000 transactions, fraud rate 1%:

1. Positives (fraud) = 100, negatives = 9,900.
2. A "model" calls everything non-fraud.
3. Accuracy = 9,900 / 10,000 = **99%**.
4. But fraud recall = 0 / 100 = **0%**: it caught no fraud; the model is completely useless.

Lesson: with unequal classes look at recall, precision, F1 or PR-AUC instead of accuracy, and compare with the majority baseline.

### 23.7 Common questions answered

**Question: Why can't precision and recall both be raised together?** Lowering the threshold calls more things yes: recall rises, but false yeses also rise, so precision falls. Raising the threshold does the reverse. So a balance has to be chosen.

**Question: Why does F1 use the harmonic mean instead of the ordinary average?** The harmonic mean pulls toward the smaller value. With precision 100% and recall 2% the ordinary average is 51% (misleading), but F1 ≈ 3.9%, which shows the model's weakness correctly.

**Question: Is a separate test set still needed after cross-validation?** Yes, if cross-validation was used to choose the model or parameters. Only evaluating once on an untouched test set after the choice gives an unbiased result (section 17.8).

**Remember:** holdout, random subsampling, k-fold (k = 10), LOOCV, bootstrap. Accuracy = (TP + TN)/total; Precision = TP/(TP + FP); Recall = TP/(TP + FN); Specificity = TN/(TN + FP); F1 = 2PR/(P + R). ROC-AUC = ranking; PR-AUC for rare positives. 99% accuracy with 1% fraud can be meaningless.

**Likely exam questions for Part 2:**

1. Write the dimensions of data quality. Identify four problems in a messy table.
2. Compare mean and median imputation; which is better with outliers, and why?
3. Apply equal-frequency binning to given data and smooth by mean, median and boundary.
4. Detect outliers with the IQR rule.
5. Compute min–max and z-score normalization; why must parameters come from the training set only?
6. What is data leakage? Show the wrong and right workflows.
7. Write the difference between feature selection and feature extraction.
8. What is the margin in SVM? What is the margin for w = (3, 4)?
9. Derive SVM's dual problem from the primal; explain the role of support vectors.
10. Write the difference between weak and strong duality.
11. What is the role of C in the soft margin? Explain slack variables.
12. What is the kernel trick? Show φ for the (1 + xᵀz)² kernel.
13. Compute accuracy, precision, recall, specificity and F1 from a confusion matrix.
14. Show with an example why accuracy misleads for a rare class.

## Quick Revision and Likely Questions

Reading just this part the night before the exam brings back the skeleton of the whole slide set.

### Key formulas

| Topic | Formula |
| --- | --- |
| Support | σ(X∪Y) / N |
| Confidence | σ(X∪Y) / σ(X) |
| Lift | Confidence / s(Y) |
| Precision | TP / (TP + FP) |
| Recall | TP / (TP + FN) |
| Accuracy | (TP + TN) / N |
| F1 | 2PR / (P + R) |
| MAE | Mean of absolute errors |
| RMSE | √(mean error²) |
| Euclidean distance | √Σ(pᵢ − qᵢ)² |
| Number of cuboids (n dimensions) | 2ⁿ |
| Weighted average | Σ SUM / Σ COUNT |

### One-line memory list

- KDD: Selection → Preprocessing → Transformation → Data Mining → Interpretation/Evaluation.
- Four qualities of a pattern: valid, novel, useful, understandable.
- Predictive: classification, regression, forecasting, collaborative filtering. Descriptive: clustering, association, anomaly detection.
- Data warehouse (Inmon): subject-oriented, integrated, time-variant, non-volatile.
- Three models: enterprise warehouse, data mart (dependent/independent), virtual warehouse.
- ETL: Extract → Clean → Transform → Load → Refresh.
- Metadata: structural, operational, lineage.
- OLAP operations: roll-up, drill-down, slice, dice, pivot.
- Measures: distributive (SUM), algebraic (AVG), holistic (MEDIAN).
- Five primitives: task-relevant data, kind of knowledge, background knowledge, interestingness, presentation.
- Concept hierarchies: schema, set-grouping, operation-derived, rule-based.
- Coupling: no, loose, semi-tight, tight.

### Likely exam questions (which chapter has the answer)

1. Write the difference between data mining and KDD; explain the steps of KDD with a diagram. (Chapter 2)
2. Write the difference between database retrieval and data mining with examples. (Chapter 1)
3. The difference between classification and clustering; draw the steps of classification. (Chapters 4, 5)
4. From a transaction table, find a rule's support, confidence and lift. (Chapter 6)
5. Compute precision, recall and F1 from a confusion matrix; why does accuracy mislead on imbalanced data? (Chapter 7)
6. Write Inmon's definition and explain the four properties with examples. (Chapter 8)
7. Explain the three-tier data warehouse architecture with a diagram; write the steps of ETL. (Chapter 9)
8. Write the differences between OLTP and OLAP as a table. (Chapter 10)
9. Draw a data cube and show roll-up, drill-down, slice, dice and pivot. (Chapter 11)
10. The difference between distributive, algebraic and holistic measures; why is the average of averages wrong? (Chapter 11)
11. What are data mining primitives? Write the four kinds of concept hierarchy with examples. (Chapter 12)
12. Write a DMQL query for an association task; the difference between DMQL and SQL. (Chapter 13)
13. Draw the architecture of a data mining system; explain the four kinds of coupling. (Chapter 14)

## Glossary

Simple meanings of every technical term used in the note, in alphabetical order.

| Term | Meaning |
| --- | --- |
| Aggregation | Combining many values into one: sum, average, count. |
| Algebraic measure | A value obtained by formula from a few distributive measures, e.g. AVERAGE = SUM / COUNT. |
| Anomaly / Outlier | A record very different from the rest of the data, e.g. a sudden huge transaction. |
| Apriori | An algorithm for finding frequent itemsets; it skips supersets of sets that are not frequent. |
| Association rule | A rule X → Y: the tendency for Y to be present when X is. |
| Attribute | A column or feature of a table, e.g. age, income. |
| Baseline | The simplest method, used for comparison; a model must beat it. |
| Binning | Sorting values into a few bins and smoothing them by the bin's mean, median or boundaries. |
| Class | The label predicted in classification, e.g. Yes/No. |
| Classification | Placing a record in one of a set of known classes. |
| Clustering | Grouping similar records without labels. |
| Concept hierarchy | Levels of data: city → country, day → month → year. |
| Confidence | The fraction of records with X that also have Y: σ(X∪Y) / σ(X). |
| Confusion matrix | A 2×2 table of actual vs predicted classes: TP, FN, FP, TN. |
| Cross-validation (k-fold) | Splitting data into k parts, making each part the test set once, evaluating k times and averaging. |
| Cuboid | A smaller cube obtained by aggregating a data cube at some level; 2ⁿ for n dimensions. |
| Data cube | A multidimensional table of measures arranged by several dimensions. |
| Data leakage | The model getting, while learning, information that will not exist at real prediction time; the score looks falsely good. |
| Data mart | A small part of the warehouse for one department. |
| Data warehouse | A store of clean, integrated, historical data from many sources, built for analysis. |
| DBSCAN | Density-based clustering; makes dense areas into clusters and treats points in empty areas as outliers; the number of clusters need not be given. |
| Decision tree | A model shaped like a tree of questions; each branch is a condition, ending in a class. |
| Dice | Extracting a smaller sub-cube with conditions on several dimensions. |
| Dimension | A side from which data is split and viewed: Product, Time, Region. |
| Distributive measure | Can be obtained by directly combining the results of pieces: SUM, COUNT, MIN, MAX. |
| Drill-down | Going from less detail to more detail: year → month. |
| Dual problem (SVM) | The problem written only in Lagrange multipliers αᵢ: max Σαᵢ − ½ΣΣαᵢαⱼyᵢyⱼxᵢᵀxⱼ. |
| Edge | A small computer kept near the data source, where initial checks happen. |
| Entropy / Information gain | Entropy measures how mixed the data is; information gain is how much splitting by an attribute reduces the mix. |
| ETL | Extract, Transform, Load: bringing data from sources, cleaning it and loading it into the warehouse. |
| Euclidean distance | The straight-line distance between two points: √Σ(pᵢ − qᵢ)². |
| F1 score | The harmonic mean of precision and recall: 2PR / (P + R). |
| Feature selection / extraction | Selection keeps a subset of the original columns; extraction (e.g. PCA) builds new columns. |
| FP-Growth | An algorithm that builds an FP-tree and finds frequent itemsets without candidates. |
| Frequent itemset | An itemset whose support is at least minsup. |
| Holistic measure | Cannot be obtained without seeing all the data: MEDIAN, MODE, PERCENTILE. |
| Hyperplane | wᵀx + b = 0; a line in two dimensions, a plane in three, a hyperplane in more. |
| Imbalanced data | One class much rarer than the other, e.g. 1% fraud. |
| Imputation | Filling missing values with estimates (mean, median, mode, model). |
| IQR rule | Values below Q1 − 1.5·IQR or above Q3 + 1.5·IQR are possible outliers. |
| Isolation Forest | An anomaly detection algorithm; a point that gets isolated very quickly by random splits is an anomaly. |
| K-Means | Clustering that sets k centres, puts each point with its nearest centre and updates the centres repeatedly. |
| KDD | Knowledge Discovery in Databases: the whole process from selection to evaluation. |
| Kernel trick | Computing high-dimensional dot products with K(xᵢ, xⱼ) = φ(xᵢ)ᵀφ(xⱼ) without going to the high dimension. |
| KKT condition | αᵢ[yᵢ(wᵀxᵢ + b) − 1] = 0; αᵢ > 0 only for support vectors. |
| Lagrange multiplier | The weight of the fine for breaking a constraint (λ, μ, α); joins constraints to the objective. |
| Leakage | The model seeing information that will not exist at real prediction time. |
| Lift | Confidence divided by s(Y); above 1 means a positive relationship. |
| LOF (Local Outlier Factor) | Finds outliers by checking how much less dense a point's neighbourhood is than its neighbours'. |
| MAE | Mean absolute error: the average of the absolute values of the errors. |
| Margin (SVM) | The width of the empty street between the two classes, M = 2/‖w‖. |
| Measure | The number in a cube's cells: Sales, Revenue, GPA. |
| Metadata | Data about data: table structure, sources, refresh times. |
| Min–max normalization | x′ = (x − min)/(max − min), with the training min/max. |
| Missingness indicator | A 0/1 column saying whether a value was missing. |
| Naïve Bayes | Predicts the class with the probability formula (Bayes' theorem); assumes attributes are independent of each other. |
| Normalization | Bringing numbers on different scales into the same range, e.g. 0 to 1. |
| OLAP | Online Analytical Processing: multidimensional analysis of historical data. |
| OLTP | Online Transaction Processing: fast writing and reading of daily transactions. |
| One-hot encoding | A separate 0/1 column for each value of a nominal category: CSE → (1, 0), EEE → (0, 1). |
| Overfitting | Memorising the training data and doing badly on new data. |
| Pivot | Viewing the cube with its axes swapped; the data does not change. |
| Precision | Of those the model called positive, the fraction really positive: TP / (TP + FP). |
| RBF kernel | exp(−γ‖x − z‖²); with large γ the influence is local. |
| Recall (sensitivity) | The fraction of real positives caught: TP / (TP + FN). |
| Regression | Predicting a continuous number. |
| RMSE | The square root of the mean squared error; punishes large errors more. |
| ROC-AUC | The area under the TPR vs FPR curve over all thresholds; 0.5 random, 1 perfect. |
| Roll-up | Summing from a more detailed to a less detailed level: month → year. |
| Silhouette score | A measure of clustering quality from −1 to 1; near 1 means well-separated clusters. |
| Slack variable (ξ) | The amount each point breaks the rule in a soft margin; the fine is CΣξᵢ. |
| Slice | Pulling one sheet out of the cube by fixing one value of one dimension. |
| Soft margin / C | An SVM that accepts some errors; large C = narrow margin, fewer errors, overfitting risk. |
| Specificity | TN/(TN + FP): the fraction of real nos correctly called no. |
| Star schema | A fact table in the middle with dimension tables around it; the usual warehouse structure. |
| Support | The fraction of all records containing the itemset: σ(X∪Y) / N. |
| Support vector | The training points closest to the boundary, which decide the hyperplane. |
| SVM (Support Vector Machine) | A classifier that draws the boundary leaving the widest gap between two classes. |
| Test set | Data not used in building the model, only for evaluation. |
| Threshold | A score limit; above it a case is counted positive. |
| Training set | The labelled data the model learns from. |
| Z-score standardization | z = (x − μ)/σ; how many standard deviations from the mean. |
