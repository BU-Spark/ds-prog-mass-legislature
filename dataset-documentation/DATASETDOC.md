***Project Information*** 
* What is the project name?
Progressive Massachusetts Legislature Tracker
* What is the link to your project’s GitHub repository?   
https://github.com/BU-Spark/ds-prog-mass-legislature 
* What is the link to your project’s Google Drive folder? \*\**This should be a Spark\! Owned Google Drive folder \- please contact your PM if you do not have access\*\**  
https://drive.google.com/drive/u/0/folders/1dNk2-RkF6ljlC1y0v6_QVCdF8fP9U75Y 
* In your own words, what is this project about? What is the goal of this project?   
The goal is to track what happens to the bills on their legislative agenda as they move through the Massachusetts Legislature. This branch covers data collection: getting each agenda bill's details, text, and history into a structured format so the rest of the project can build on.
The legislative timeline branch extends the matching process to include study orders, allowing the project to identify additional connections between bills as they move through the legislature. The budget matching branch compares legislative proposals against the Massachusetts state budget to identify potentially related policies. It combines semantic similarity, policy-specific wording, and statutory references to improve matching accuracy.

* Who is the client for the project?  
Progressive Mass 
* Who are the client contacts for the project? 
Jonathan Cohn: jrfcohn@gmail.com 
Hewon Hwang: hewon.hwang@gmail.com
* What class was this project part of?
DS 539: Data science practicum 

***Dataset Information***

* What data sets did you use in your project? Please provide a link to the data sets; this could be a link to a folder in your GitHub Repo, Spark! owned Google Drive Folder for this project, or a path on the SCC, etc. 
The dataset is within the GitHub repo under the folder Output: https://github.com/BU-Spark/ds-prog-mass-legislature/tree/feature/streamlit-app/output 
* Please provide a link to any data dictionaries for the datasets in this project. If one does not exist, please create a data dictionary for the datasets used in this project. **(Example of data dictionary)**  

Fields in each `agenda_bills.jsonl` record:

| Field | Description |
| :---- | :---- |
| `bill_number` | Assigned bill number, e.g. `H.3422`. Null if the docket hasn't been assigned one. |
| `title` | Bill title, e.g. "An Act establishing a jail and prison construction moratorium" |
| `description` | Intended to hold the "By Representative…" description. Currently always null (see Known Issues). |
| `presenter` | Lead sponsor |
| `bill_url` | URL that was scraped (usually the docket page) |
| `bill_page_url` | Official bill page |
| `bill_text_url` | Bill text page |
| `pdf_url` | Bill PDF |
| `history_url` | Bill history page |
| `filed_date` | Filing date from the PDF, ISO format (`YYYY-MM-DD`) |
| `bill_text` | Full bill text, one paragraph per line |
| `history` | List of actions, each with `date` (`M/D/YYYY`), `branch`, `action`, `related_bill` |
| `agenda_source_url` | The URL as it appeared in the agenda list |

Fields in each `legislative_actions.csv` record:

| Field | Description |
| :---- | :---- |
| `Date` | Date action took place (`M/D/YYYY`) |
| `Branch` | Chamber taking action (`House`, `Senate`, or `Joint` |
| `Bill Name` | Bill title, e.g. "An Act establishing a jail and prison construction moratorium" |
| `Bill Number` | Assigned bill number, e.g. `H.3422` or `S.1127`. Null if the docket hasn't been assigned one.|
| `Bill Content` | Web link pointing to the official bill page|
| `Stage` |  Classification category of the bill's current standing (`Referred`, `Hearing`, `Extension`, `Concurred`, `Accompanied`) |
| `Action` | Full raw text description of the recorded action |
| `Related Bill` | Referenced companion bills, study orders, or new drafts|
| `Source` |Legislative history page link|

 

* What keywords or tags would you attach to the data set?  
  * Domain(s) of Application:  Legislation, Sustainability, Health, Civic Tech, Voting, Housing, Policing, Budget, Education, Transportation, Data scraping,  

*The following questions pertain to the datasets you used in your project.*   
*Motivation* 

* For what purpose was the dataset created? Was there a specific task in mind? Was there a specific gap that needed to be filled? Please provide a description. 

The dataset was created to document the historical timeline of bills and the relationships between legislative bills to ensure transparency in what is occurring within the Massachusetts state legislature. 

*Composition*
* What do the instances that comprise the dataset represent (e.g., documents, photos, people, countries)? Are there multiple types of instances (e.g., movies, users, and ratings; people and interactions between them; nodes and edges)? What is the format of the instances (e.g., image data, text data, tabular data, audio data, video data, time series, graph data, geospatial data, multimodal (please specify), etc.)? Please provide a description.   

The dataset comprises bill information and history scraped from the Mass legislative website. The dataset is in a tabular format, with new rows created for each bill history.

* How many instances are there in total (of each type, if appropriate)?  
     43 bills are being scraped and tracked on the Progressive Mass website. The bills will then be crawled through other bills and study orders (not the original link) to see what is happening to the initial bill. 
* Does the dataset contain all possible instances or is it a sample (not necessarily random) of instances from a larger set? If the dataset is a sample, then what is the larger set? Is the sample representative of the larger set? If so, please describe how this representativeness was validated/verified. If it is not representative of the larger set, please describe why not (e.g., to cover a more diverse range of instances, because instances were withheld or unavailable).  
	The dataset includes only 43 bills from the Massachusetts Legislature. The client chose them as they were of interest. There is no guarantee that the sample is representative of the population, and it was not necessarily designed to be representative.
* What data does each instance consist of? “Raw” data (e.g., unprocessed text or images) or features? In either case, please describe it.   
	Raw data - text scraped from https://malegislature.gov/ 
* Is there any information missing from individual instances? If so, please describe why this information is missing (e.g., because it was unavailable). This does not include intentionally removed information, but might include redacted text.   
	Any missing information is due to the source, https://malegislature.gov/, not providing it.
* Are there recommended data splits (e.g., training, development/validation, testing)? If so, please describe these splits, explaining the rationale behind them  
	N/a 
* Are there any errors, sources of noise, or redundancies in the dataset? If so, please provide a description.   
	Any errors in information are due to the source, https://malegislature.gov/, having incorrect information. 
* Is the dataset self-contained, or does it link to or otherwise rely on external resources (e.g., websites, tweets, other datasets)? If it links to or relies on external resources,   
	It uses https://malegislature.gov/ 
  * Are there guarantees that they will exist, and remain constant, over time;  
	No, it will change as the legislature updates it.
  * Are there official archival versions of the complete dataset (i.e., including the external resources as they existed at the time the dataset was created)?  
	The data was collected from https://malegislature.gov/.
  * Are there any restrictions (e.g., licenses, fees) associated with any of the external resources that might apply to a dataset consumer? Please describe all external resources and any associated restrictions, as well as links or other access points as appropriate.
N/a    
* Does the dataset contain data that might be considered confidential (e.g., data that is protected by legal privilege or by doctor-patient confidentiality, data that includes the content of individuals’ non-public communications)? If so, please describe it.   
	No, the data is publicly available and accessible.
* Does the dataset contain data that, if viewed directly, might be offensive, insulting, threatening, or might otherwise cause anxiety? If so, please describe why.   
	N/a.
* Is it possible to identify individuals (i.e., one or more natural persons), either directly or indirectly (i.e., in combination with other data) from the dataset? If so, please describe how.   
	The dataset does not include personal identifiers.
* Dataset Snapshot: if there are multiple datasets, please include multiple tables for each dataset. 

output/legislative_actions.csv - action-level tabular dataset where each row corresponds to one event in a bill's history.
Columns: Date, Branch, Bill Name, Bill Number, Bill Content, Stage, Action, Related Bill, Sources

| Size of dataset | 58KB |
| :---- | :---- |
| Number of instances | 232  |
| Number of fields  | 9 |
| Labeled classes | n/a  |
| Number of labels  | n/a  |


  
*Collection Process*

* What mechanisms or procedures were used to collect the data (e.g., API, artificially generated, crowdsourced \- paid, crowdsourced \- volunteer, scraped or crawled, survey, forms, or polls, taken from other existing datasets, provided by the client, etc.)? How were these mechanisms or procedures validated?  
	We scraped the data from https://malegislature.gov/ using BeautifulSoup. We validated the data by hand.
* If the dataset is a sample from a larger set, what was the sampling strategy (e.g., deterministic, probabilistic with specific sampling probabilities)?  
	NA
* Over what timeframe was the data collected? Does this timeframe match the creation timeframe of the data associated with the instances (e.g., recent crawl of old news articles)? If not, please describe the timeframe in which the data associated with the instances was created. 
	The data was scraped in October and is static. 

*Preprocessing/cleaning/labeling* 

* Was any preprocessing/cleaning/labeling of the data done (e.g., discretization or bucketing, tokenization, part-of-speech tagging, SIFT feature extraction, removal of instances, processing of missing values)? If so, please provide a description. If not, you may skip the remaining questions in this section.   
	We scraped the data from the Massachusetts Legislature website.
* Were any transformations applied to the data (e.g., cleaning mismatched values, cleaning missing values, converting data types, data aggregation, dimensionality reduction, joining input sources, redaction or anonymization, etc.)? If so, please describe it.   
* Was the “raw” data saved in addition to the preprocessed/cleaned/labeled data (e.g., to support unanticipated future uses)? If so, please provide a link or other access point to the “raw” data; this could be a link to a folder in your GitHub Repo, Spark\! owned Google Drive Folder for this project, or a path on the SCC, etc.  
* Is the code that was used to preprocess/clean the data available? If so, please provide a link (e.g., an EDA notebook/script in the GitHub repository). 

*Uses* 

* What tasks has the dataset been used for so far? Please provide a description.   
	To find textual similarities and to examine bill timelines. We put it on our webpage.
* What (other) tasks could the dataset be used for?  
	For future tracking of legislative topics for Progressive Mass, the dataset can be extended to include all Massachusetts State Legislature bills and their history to see how many bills are actually passed vs. those that entered a study order. 

* Is there anything about the composition of the dataset or the way it was collected and preprocessed/cleaned/labeled that might impact future uses?   
We collected information specific to the features we wanted to display on the website. If more information is needed, other users would need to re-scrape the data.

* Are there tasks for which the dataset should not be used? If so, please provide a description.
	N/A 

*Distribution*

* Based on discussions with the client, what access type should this dataset be given (eg., Internal (Restricted), External Open Access, Other)?
	External Open Access
*Maintenance* 

* If others want to extend/augment/build on/contribute to the dataset, is there a mechanism for them to do so? If so, please describe it. 
## How To Use

You'll need Python 3 and [Git](https://git-scm.com).

```bash
# Clone the repo and switch to this branch
git clone https://github.com/BU-Spark/ds-prog-mass-legislature.git
cd ds-prog-mass-legislature
git checkout dev

# Install dependencies (requests, beautifulsoup4, pypdf)
pip install -r requirements.txt

# Step 1: find the bills on the agenda -> agenda_bill_urls.csv
python discover_agenda_bills.py

# Step 2: scrape each bill -> output/agenda_bills.jsonl
python scrape_agenda.py
Change how this bill goes through scraping the website selected 

# Step 3: Crawl companion and referenced bills -> output/all_bills.jsonl & output/bill_relationships.csv
python crawl_related_bills.py --max-bills 500

# Step 4: Export denormalized actions -> output/legislative_actions.csv
python export_actions.py


# Run the automated budget matching tests
```


*Other*

* Is there any other additional information that you would like to provide that has not already been covered in other sections?


