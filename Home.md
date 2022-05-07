<h1 align="center"> Welcome to Team 0107 Wiki Page! </h1>

# Current Working Branch : main (FINISHED!)

## Problem
Currently The College of New Jersey does not have a centralized database that provides information regarding the energy consumption of all buildings on campus. In addition there does not exist a user-friendly web application associated with said database; therefore one must search through multiple excel sheets to find and analyze the data they need. Furthermore due to the lack of a database, visualization tools such as graphs and infographics are not readily available. 

## Solution 
In order to address the problem stated above our team will design, develop, and implement a centralized database that will focus on the two different energy sources used throughout campus: natural gas and electricity. Our initial approach will be evaluating our current datasets, focusing on the different energy usage and associated cost for each building on campus, and calculating the cost for future buildings. We can not state yet if we’re going to focus on residential halls or academic buildings because we have not determined the relationship between the buildings and the list of electric and natural gas meters.
However, our backup plan if we are unable to obtain the relationship between the meters and the on campus buildings, we will instead approach the entire campus’s energy consumption by focusing more on the square footage of buildings. We are currently evaluating if we can create the relationship between a building’s square footage and the energy it can potentially consume. 


## Data Collection
We plan to build a centralized database that makes all the data regarding the demand of energy at the college easy to read. Different filters will be added so that data relating to specific buildings can be displayed. For example, if one wishes to look at energy demand in relation to residence halls or science buildings on campus, a filter can be applied. Data was given to us about the costs of each meter at TCNJ, dating back to 2009. There are different types of energy used at the college, including natural gas and electric. These excel files provide insightful information such as the electric and natural gas energy usage and their respective costs. Costs relating to natural gas come from the college, but costs relating to the electric after provided by PSE&G. We will need to into this company to see where these costs come from. Data specifically describing which meter relates to certain buildings is not available to us. This became clear after speaking with Mr. Romano. We will have to allocate the costs to each building based on its usage or square footage. 
We will begin by looking at residential buildings. These buildings house many students and demand a lot of energy to power. We are aware of the college’s Greener Going Forward Sustainability Plan therefore we are hoping to provide a total amount of carbon equivalent emissions from each residential building. After this, we will begin to look at educational buildings on campus.
From the data provided to us from Mr. Romano, we will be focusing on a few key tabs of data. The properties data has been sorted and cleaned up to make it easier to read. In the “Properties” tab, we will utilize the gross floor area and occupancy in determining the distribution of energy demand. Data from the “Meter Entries” tab to analyze the cost of the meters at TCNJ by month, dating back to July 2009. This tab provides the usage and quantity, usage units and costs associated with each meter. The meter type, natural gas or electric, is also specified.

## User Case - Pseudo Code
```
building profile attributes
	property #
	year built
	energy source - electric or natural gas
	usage

if admin_user display login page
	if valid credentials display admin_user dashboard
		display ui buttons for add, edit, remove building information
		display ui buttons for add, edit, remove energy source information 
		add button get to landing page like client_user landing page
else display client_user landing page
	display list of building profiles pages
	when client_user select building call out to the database
	database renders building profile page 
	call out to quickcharts.io API to get graph data & display within page
```

## Diagrams
### Quad Chart
![](https://github.com/TCNJ-degoodj/cab-project-01-7/blob/main/doc/img/Quad%20Chart.png)
### Use Case Diagram - (IIa)
![](https://github.com/TCNJ-degoodj/cab-project-01-7/blob/main/doc/img/Screen%20Shot%202022-02-16%20at%206.27.55%20PM.png)
### UI Mockup
![](https://github.com/TCNJ-degoodj/cab-project-01-7/blob/main/doc/img/mockup.png)
### 5 Year Cost vs. Electricity
![](https://github.com/TCNJ-degoodj/cab-project-01-7/blob/main/doc/img/costQuantity.PNG)
### Cost vs. Month 
![](https://github.com/TCNJ-degoodj/cab-project-01-7/blob/main/doc/img/monthCost.PNG)
### ER Digram
![](https://github.com/TCNJ-degoodj/cab-project-01-7/blob/stage-III/doc/img/updated%20ER%20diagram.png)
### Relational Schema
![](https://github.com/TCNJ-degoodj/cab-project-01-7/blob/stage-III/doc/img/updated%20relational%20diagram.png)

## Data Visualization

Data can be visualized using the following UI.![](https://github.com/TCNJ-degoodj/cab-project-01-7/blob/main/doc/img/afc81e8621354c0bb2624df2bc56fa65.png)

The current UI has options for viewing overall trends and changes over the selected time frames.

Included in this is the ability to view by either Electric or Natural gas.

When attempting a view that includes specific building type, the building type's usage as dictated by their percentage square footage will be included to assist in visualization.