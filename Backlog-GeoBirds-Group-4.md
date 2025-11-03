# Welcome to the GeoBirds Group 4 Backlog Wiki
Last update: 3 November, 2025

## Weekly Meetings
* Sprint planning meetings: every monday at 13:30 on campus
* Additional weekly update meeting (optional): friday online/on campus



## Problem definition

GeoBirds' goal is to link transportation companies with empty trucks to companies who need to ship something. Right now 25% of trucks still run empty. GeoBirds tries to fill up this empty space with their product. Right now, it is unclear what kind of goods companies need to transport. That's where we come in.

Goal: Classify businesses to check whether they handle any bulk product. We want to know which companies can be matched with bulk transportation companies. The goal is to classify businesses into Liquid Bulk, Solid Bulk or No Bulk, based on data from the KVK (the Dutch chamber of commerce).

* Main research question: 

"How can businesses be classified using ML techniques to check whether they handle bulk products by type?"

* Subquestions:

1) "How can the companies be classified in Liquid Bulk, Solid Bulk or No Bulk using a large language model (LLM)?"
2) "Does the addition of the feature 'proximity to storage tanks' to the Neural Network (NN) add any value to the results? Compared to only the features used for the LLM."
3) "What are possible limitations of the methods we use and how could this be improved?


## Project Backlog

<img width="1167" height="660" alt="image" src="https://github.com/user-attachments/assets/1bfd8704-b300-46a5-897c-40d046c39b07" />

## Changes/updates in the backlog
**28 October 2025 (Tuesday)**
* New Task(s):
1. Update backlog, create slides for problem definition and data exploration: Gijs
2. Create slides for conclusion and discussion: Simone
3. Create slides for methodology: Sara
4. Create slides for results: Thijs
* Completed Task(s): The tasks defined on Monday October 27th were finished.
* Other Notes: See minutes of meetings

**27 October 2025 (Monday)**
* New Task(s):
1. Update the read.me file, write a part of the discussion, update the backlog, email Benjamin: Gijs
2. Write the conclusion, rename weak label model, finish final results table: Simone
3. Write a part of the discussion, update the barchart with final results: Sara
4. Add final results to the main notebook, create weak labels on the validation set, add to discussion: Thijs
* Completed Task(s): The tasks defined on Tuesday October 21st were finished.
* Other Notes: See minutes of meetings


**21 October 2025 (Tuesday)**
* New Task(s):
1. Add AI Statement, check of main notebook is consistent, update backlog, email TA's: Gijs
2. Manually relabel uncertain classifications after training once, create table and barplot of all model results: Simone
3. Write proof of concept data subset, visualise results (learning curve and F1 scores): Sara
4. Training the last models (manual relabel, mixed labels), put all results in main notebook: Thijs
5. Read assessment rubric
* Other Notes: See minutes of meetings

**17 October 2025 (Friday)**
* Completed Task(s): The tasks defined on Tuesday October 14th were finished.
* Reasons/Context: Check-in meeting with TA's
* Other Notes: See minutes of meetings

**14 October 2025 (Tuesday):**
* New Task(s):
1. Update backlog, add past and current challenges to main notebook and backlog: Gijs
2. Add information to the main notebook about web scraping and training the model on dutch descriptions only: Simone
3. Dive further into optimising the web scraping and cleaning the output of the web scraping: Sara
4. Modify the model to be able to classify mixed bulk as well, and run the model including the web scraping data: Thijs
* Completed Task(s): The tasks defined on Monday October 13th were finished.
* Reasons/Context: Catchup meeting about projectmanagement
* Other Notes: See minutes of meetings

**13 October 2025 (Monday):**
* New Task(s):
1. Update backlog, upload midterm presentation slides, revalidate 1/3 of the validation dataset: Gijs
2. Write feedback report, revalidate 1/3 of the validation dataset: Simone
3. Do research on website scraping, revalidate 1/3 of the validation dataset: Sara
4. Run the model with only dutch descriptions, add extra output column (mixed freight): Thijs
* Completed Task(s): The tasks defined on Friday October 10th were finished.
* Other Notes: See minutes of meetings

**10 October 2025 (Friday): Midterm Meeting**
* Completed Task(s): The tasks defined on Tuesday October 9th were finished.
* Stakeholder Feedback: See feedback report midterm meeting in our Geobirds Backlog
* Other Notes: See minutes of meetings

**9 October 2025 (Thursday):**
* New Task(s):
1. Create presentation slides of Problem Introduction, Data Exploration: Gijs
2. Create presentation slides of Method, Pipeline: Sara
3. Create presentation slides of Progress: Thijs
4. Create presentation slides of Results, Struggles, Next Steps: Simone
* Completed Task(s): The tasks defined on Tuesday October 7th were finished and discussed
* Other Notes: See minutes of meetings

**7 October 2025 (Tuesday):**
* New Task(s):
1. Next steps (proof of concept with synthetic data + web scraping for better descriptions), summary of what was discussed: Simone
2. Model selection justification: Gijs
3. Zero shot labeling: Thijs
4. Model evaluation (training curve plot, results/scores): Thijs
5. Problem definition explanation: Sara
* Completed Task(s): The tasks defined on Monday October 6th were done and discussed.
* Other Notes: See minutes of meetings

**6 October 2025 (Monday):**
* New Task(s):
1. Data Exploration: Simone
2. Feature engineering (justification for our features): Simone
3. Exploring cost sensitive learning: Simone
4. Visualizing data (map) update: Gijs
5. Weak labeling based on our own list of keywords → keywords and counts: Gijs
6. Model training: Thijs
7. Intermediate results: Thijs
8. Machine learning pipeline → flow-chart of model: Sara
9. Creating test / validation set visualization (pie chart of distribution): Sara
* Completed Task(s): Model was run and problem were identified and informed Benjamin about the problem of very low proportion of liquid/solid bulk classes.
* The suggested methods from Benjamin for tackling the problem were explored
* Other Notes: See minutes of meetings

**29 September 2025 (Monday):**
* New Task(s): 
1. Adapt the keywords to improve the weak labels : Sara & Simone
2. Run the model with the entire dataset         : Thijs
* Completed Task(s): 2/3rd of cases are manually labeled, initial training of the model completed
* Removed or Deprioritised Task(s): -
* Reasons/Context: -
* Stakeholder Feedback: -
* Risks & Challenges: -
* Other Notes: See minutes of meetings

**26 September 2025 (Friday):**
* New Task(s): 
1. Manually label 1000 cases for the validation set : Gijs, Sara & Simone (~333 cases each)
2. Train the model on weak labels : Thijs
* Completed Task(s): Initial version of model created, data cleaned, visualization finished
* Removed or Deprioritised Task(s): -
* Reasons/Context: -
* Stakeholder Feedback: -
* Risks & Challenges: -
* Other Notes: See minutes of meetings

**22 September 2025 (Monday):**
* New Task(s):
1. Cleaning the data : Simone & Sara
2. Visualizing the data (creating a map of the companies) : Gijs
3. Creating a Large Language Model & Neural Network : Thijs
* Completed Task(s): exploration of ML techniques
* Removed or Deprioritised Task(s): -
* Reasons/Context: -
* Stakeholder Feedback: We went to GeoBirds at YesDelft for a kick-off meeting. We discussed the dataset, our proposed ML pipeline, methods we and they thought were useful and other questions we had. They provided us with some tips as well.
* Risks & Challenges: -
* Other Notes: See minutes of meetings
<br/><br/>

**18 September 2025 (Thursday):**
* New Task(s): Explore ML techniques we could use (all)
* Completed Task(s): Project Setup
* Removed or Deprioritised Task(s): - 
* Reasons/Context: - 
* Stakeholder Feedback: - 
* Risks & Challenges: We observed some missing data points in our dataset. We decided on which to ignore/delete etc.
* Other Notes: See minutes of meetings
<br/><br/>

**Empty example:**
* Date:
* New Task(s):
* Completed Task(s):
* Removed or Deprioritised Task(s):
* Reasons/Context:
* Stakeholder Feedback:
* Risks & Challenges:
* Other Notes: See minutes of meetings



## Minutes of meetings
* **28th of October** (on-campus):
1. Lecture on how to present/pitch our project by Lori Tavasszy
2. Afterwards, we discussed how we wanted to structure our final presentation
3. We divided the presentation into equal parts and assigned according tasks
<br/><br/>

* **27th of October** (online):
1. Meeting with project team, discussing latest results and performed tasks
2. We discussed the final tasks we have to do to be ready for milestone 3
3. We divided new tasks concerning updating the repository and finalising the main notebook
4. We discussed how we want to tackle the final presentation
<br/><br/>

* **21st of October** (online):
1. Meeting with project team, discussing latest results
2. We discussed the last steps we could take to improve the model and our project results
3. We divided new tasks concerning updating the main notebook and running the last models
<br/><br/>

* **17th of October** (online):
1. Weekly check-in meeting with Jingkun & Xuejiao, regarding our progress and the models we are training at the moment
2. We discussed the current model results
3. Xuejiao suggested to create an extra stap after the first model training, in which we manually adjust uncertain labels to the correct ones, and then train the model again
<br/><br/>

* **14th of October** (on-campus):
1. Catchup meeting with Mahnam regarding our progress regarding our teamwork and projectmanagement
2. Discussed how we all felt the project is going and if we are happy with how we work as a team
3. Conclusion was that we are happy with the progress and the way we manage the project
4. After the catchup meeting, we discussed next steps and divided new tasks concerning model improvement and updating the main notebook
<br/><br/>

* **13th of October** (online):
1. Meeting in which we discussed the feedback on the midterm presentation
2. Discussed our plan of action for the last 2 sprints
3. Discussed what tasks were necessary to improve our model
4. Divided tasks concerning model improvement, data validation, etc.
<br/><br/>

* **10th of October** (on-campus):
1. Midterm meeting in which we presented our progress to the teachers, TA's and Benjamin from Geobirds
2. We received a lot of useful feedback which we will use to improve our model during the last 2 sprints
3. A full report on the feedback that was given can be read in our Geobirds repository
<br/><br/>

* **9th of October** (online):
1. Meeting in which we discussed what is needed for the presentation
2. Divided remaining tasks concerning the presentation
<br/><br/>

* **7th of October** (on-campus):
1. Second meeting with TA - prepared questions were asked and discussed what is needed for presentation
2. Divided remaining tasks for the main notebook
<br/><br/>

* **6th of October** (online):
1. Discussed the results of the model Thijs created
2. Prepared questions to ask TA and Benjamin
2. Divided tasks for Tuesday and Friday
<br/><br/>

* **29nd of September** (on-campus):
1. Discussed cases of which the label (none, solid or liquid bulk) is uncertain
2. Altered the keywords a bit to improve the weak labels
3. Retrain the model
4. First check-in meeting with the TA
<br/><br/>

* **26nd of September** (online):
1. Discussed the model Thijs created
2. Divided the cases that need to be labeled manually
<br/><br/>

* **22nd of September** (on-campus):
1. Discussed email contact with the TA regarding the midterm meeting;
2. Started cleaning our dataset;
3. Prepared for kick-off meeting with Benjamin from GeoBirds.
<br/><br/>

* **18th of September** (on-campus):
1. Beginning of writing the backlog;
2. Discussion on what our research questions should be;
3. Figuring out what data we are going to have to use;
4. Decided on when to have weekly meetings.
<br/><br/>

* **16th of September** (on-campus):
1. Discussion about the GeoBirds Challenge, what is the challenge? What are the goals?
2. Project setup: how are we going to tackle the project? When are we going to meet? etc.



## Choices We Made
**Data & Features:**
* Use company description text as the main input feature, since other features were not informative enough.
* Visualize company locations on a map for exploratory analysis.
* Manually label ~1000 samples to build a reliable validation/test set.
* Use weak labeling based on keyword lists — though performance is limited because the descriptions are not sufficient for determining the classification and can be vague.

**Modeling Approach:**
* Testing different strategies: weak labeling, zero-shot classification.
* Address class imbalance (~97% “no bulk”) using class weights.
* Build a clear, documented pipeline showing all steps.

**Experiments & Improvements:**
* Explore oversampling, SMOTE, or adding a few very clear examples of liquid/solid bulk to help the model understand the classes and assessing the effect.
* Plan to create synthetic data (e.g., ~200 examples of fake companies with unambiguous descriptions) as a proof of concept to show the limits of our current data.
* Plan to scrape company websites later for more detailed company descriptions — this is expected to significantly improve the model’s understanding and the quality of weak labels.

**Project Management & Workflow:**
* Maintain one main notebook containing the full pipeline, explanations, and results.
* Track all observations, explanations, and next steps for transparency and reproducibility.
* Keep the backlog updated, and document feedback and decisions after each meeting.

## Challenges 
This section describes the past and current challenges that are faced during this project. They are listed in chronological order:
* When trying to visualise the dataset, there wasn't much to visualise since the dataset is mostly qualitative. Therefore, the visualisation of the dataset is very minimal.
* The dataset does not provide enough information on what kind of bulk companies are transporting, causing the weak labels to not be accurate. Therefore, the model has a hard time to train itself on the dataset. As a mitigation of this problem, scraping the company websites is proposed, as well as running the model on the Dutch descriptions only, since the English descriptions might confuse the model instead of add anything since these descriptions are so vague.
* When validating the dataset, companies which transport multiple kinds of bulk (no and/or solid and/or liquid) were found. Since at the beginning of the project the decision was made to classify companies into 1 category, this resulted in a new challenge. Besides the validation set, the model obviously experienced the same problem. A mitigation measure was taken, which was to add another output column to the model (mixed bulk), which allows for companies which are now more likely to be classified as no bulk to be classified as mixed bulk, which might add to the accuracy of the model.

## Data
Chamber of Commerce (KvK) dataset:
* Company names
* Business description (Dutch)
* Business description (English)
* Proximity to storage tanks (optional)



## Current Planned Tech Stack

1. Operating systems: MacOS and Windows
2. Programming: Python
3. Version control: GitHub (GeoBirds repository)
4. Development environment: VS Code
5. Documentation: Backlog in GitHub Wiki (personal repository)
