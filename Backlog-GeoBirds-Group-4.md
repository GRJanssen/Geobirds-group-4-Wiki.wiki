# Welcome to the GeoBirds Group 4 Backlog Wiki
Last update: 29 September, 2025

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

FEEDBACK: [Also consider adding a sub-research question related to your method and results evaluation as the final step.]
-> see sub-question 3


## Project Backlog

<img width="1198" height="602" alt="image" src="https://github.com/user-attachments/assets/7d4acee6-23d9-4930-8542-8b56a56c5666" />

FEEDBACK: [On your sprints, have a repository of handled and assigned tasks for the next one including those that are responsible.]

## Changes/updates in the backlog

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
