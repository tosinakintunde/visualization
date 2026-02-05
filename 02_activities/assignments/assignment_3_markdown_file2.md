# Data Visualization

## Assignment 3: Final Project

### Requirements:
- We will finish this class by giving you the chance to use what you have learned in a practical context, by creating data visualizations from raw data. 
- Choose a dataset of interest from the [City of Toronto’s Open Data Portal](https://www.toronto.ca/city-government/data-research-maps/open-data/) or [Ontario’s Open Data Catalogue](https://data.ontario.ca/). 
- Using Python and one other data visualization software (Excel or free alternative, Tableau Public, any other tool you prefer), create two distinct visualizations from your dataset of choice.  

- Link to the Outbreak Report:https://open.toronto.ca/dataset/outbreaks-in-toronto-healthcare-institutions/
- Link to the 2025 outbreak report dataset:https://ckan0.cf.opendata.inter.prod-toronto.ca/dataset/80ce0bd7-adb2-4568-b9d7-712f6ba38e4e/resource/37fd6601-db99-4b38-942b-d02b73c79c26/download/ob_report_2025.csv

- For each visualization, describe and justify: 
    > What software did you use to create your data visualization?
    I used Jupyter Notebook, specifically Python with the pandas and matplotlib libraries, to create this visualization.

    > Who is your intended audience? 
    The intended audience includes public health practitioners and healthcare decision makers, particularly those involved in outbreak surveillance and infection prevention in long term care homes and retirement homes.
    
    > What information or message are you trying to convey with your visualization? 
    This visualization aims to show how different types of outbreaks are distributed within the care settings that had the highest infections outbreak in Toronto in 2025. This visualization highlights differences in outbreak composition between long term care homes and retirement homes, which may inform investigation into specific prevention and preparation strategies in these settings.

    > What aspects of design did you consider when making your visualization? How did you apply them? With what elements of your plots? 
    In this visualization, I focused on simplicity in design that allows for comparability. I used side by side pie charts to allow direct comparison of outbreak type distributions. Percentage labels were included to emphasize relative contribution within each setting, rather than absolute counts.

    > How did you ensure that your data visualizations are reproducible? If the tool you used to make your data visualization is not reproducible, how will this impact your data visualization? 
    Using Python codes on jupyter notebook helps with reproducibility as these codes can be rerun. To make myself and others understand the decisions made in th codes, I commented on the codes. I intentionally mapped colors to outbreak types so that the same type is represented consistently across both charts. I also ensured that the data source was included on the chart
    
    > How did you ensure that your data visualization is accessible?  
    I try to ensure accessibility by using consistent colour mapping, clear labels, and percentage annotations so that interpretation does not rely on one dimension alone (size of the pie). 

    > Who are the individuals and communities who might be impacted by your visualization?  
    Residents and staff in long term care and retirement homes, as well as public health officials and healthcare administrators, may be impacted by insights from this visualization. Understanding differences in outbreak composition across settings can support more targeted prevention approaches and inform decision making related to outbreak control.

    > How did you choose which features of your chosen dataset to include or exclude from your visualization? 
    In my first visualization created in Microsoft Excel, I focused on the count of outbreaks by outbreak setting, which showed that long term care homes and retirement homes recorded the highest and second highest number of outbreaks in 2025. Based on this finding, I chose to focus the second visualization on these two settings and examine the distribution of outbreak type.

    > What ‘underwater labour’ contributed to your final data visualization product?
    The underwater labour that contributed to my final visualization included going back to the course material to understand and use some codes that we used in class.I also explored tthe matplotlap website and other resources.

- This assignment is intentionally open-ended - you are free to create static or dynamic data visualizations, maps, or whatever form of data visualization you think best communicates your information to your audience of choice! 
- Total word count should not exceed **(as a maximum) 1000 words** 
 
### Why am I doing this assignment?:  
- This ongoing assignment ensures active participation in the course, and assesses the learning outcomes: 
* Create and customize data visualizations from start to finish in Python
* Apply general design principles to create accessible and equitable data visualizations
* Use data visualization to tell a story  
- This would be a great project to include in your GitHub Portfolio – put in the effort to make it something worthy of showing prospective employers!

### Rubric:

| Component         | Scoring  | Requirement                                                                 |
|-------------------|----------|-----------------------------------------------------------------------------|
| Data Visualizations | Complete/Incomplete | - Data visualizations are distinct from each other<br>- Data visualizations are clearly identified<br>- Different sources/rationales (text with two images of data, if visualizations are labeled)<br>- High-quality visuals (high resolution and clear data)<br>- Data visualizations follow best practices of accessibility |
| Written Explanations | Complete/Incomplete | - All questions from assignment description are answered for each visualization<br>- Explanations are supported by course content or scholarly sources, where needed |
| Code              | Complete/Incomplete | - All code is included as an appendix with your final submissions<br>- Code is clearly commented and reproducible |

## Submission Information

🚨 **Please review our [Assignment Submission Guide](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md)** 🚨 for detailed instructions on how to format, branch, and submit your work. Following these guidelines is crucial for your submissions to be evaluated correctly.

### Submission Parameters:
* Submission Due Date: `23:59 - 11/02/2025`
* The branch name for your repo should be: `assignment-3`
* What to submit for this assignment:
    * A folder/directory containing:
        * This file (assignment_3.md)
        * Two data visualizations 
        * Two markdown files for each both visualizations with their written descriptions.
        * Link to your dataset of choice.
        * Complete and commented code as an appendix (for your visualization made with Python, and for the other, if relevant) 
* What the pull request link should look like for this assignment: `https://github.com/<your_github_username>/visualization/pull/<pr_id>`
    * Open a private window in your browser. Copy and paste the link to your pull request into the address bar. Make sure you can see your pull request properly. This helps the technical facilitator and learning support staff review your submission easily.

Checklist:
- [ ] Create a branch called `assignment-3`.
- [ ] Ensure that the repository is public.
- [ ] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [ ] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via our Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.
