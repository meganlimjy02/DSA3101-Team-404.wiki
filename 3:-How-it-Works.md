# Flow Chart


# Backend
## Introduction to Model and Packages used
* **Prophet**: Python Prophet is a forecasting tool developed by Facebook for time series analysis based on an additive model where different components of the time series such as trend, seasonality, and holidays are combined linearly to make predictions. This makes it particularly useful for datasets with irregular patterns, missing data, shifts in trends and outliers. Additionally, Prophet offers customizable parameters to fine-tune the forecasting process according to specific requirements. Users can easily tweak and adjust human-interpretable parameters to improve forecasts.

* **Pyworkforce**: PyWorkforce is a Python library designed for workforce management and scheduling problems efficiently. PyWorkforce provides functions to automate tasks such as employee scheduling, shift assignment, resource allocation, and demand forecasting. One of its key features is the ability to model common yet complex constraints and preferences faced in workforce management. Some examples include shift preferences and employee availability. PyWorkforce also seamlessly integrates with other Python libraries for data manipulation and optimization, enabling users to build end-to-end workforce management solutions. PyWorkforce thus serves as a powerful package to achieve operational efficiency and cost optimization.

* **Gurobipy**: GurobiPy is the Python interface to Gurobi, which is a mathematical optimization solver designed to solve a wide range of optimization problems efficiently. GurobiPy thus allows users to formulate optimization problems in Python by constructing mathematical models, defining objectives, constraints and parameters, and finally solving to find optimal solutions. Additionally, GurobiPy is not only capable of handling large-scale optimization problems with millions of variables and constraints but also seamlessly integrates with other Python libraries such as NumPy and Pandas. By integrating GurobiPy into Python-based workflows, users can optimize resource allocation and decision-making processes, cutting costs and improving overall efficiency.

## How to Run
The backend component of our solution can be found in the “backend” folder of our GitHub repository “DSA3101-Team-404”. The desired output can be obtained through a single function in the “Models.py” file, and that is generate_timetable(start_date). 

However, we will break down the process leading up to generate_timetable(start_date) for clarity, as this function builds on other functions. Figure _ below depicts the flow of our solution (Figure 2.3.2.1).

![Green and White Project Phases Flowchart](https://github.com/meganlimjy02/DSA3101-Team-404/assets/156450157/e0764842-2ce5-414c-b843-7db4d666a318)

Figure 2.3.2.1: Back-End Solution Flow

1. The solution begins by web scraping public holidays from the Ministry of Manpower (MOM) using get_public_holidays(year), which calls scrape_public_holidays(url, year). We used the bs4 package to do so. Thus, the model is able to detect whether a date is a Singaporean holiday without manual input.
2. We then move onto generate_forecast(start_date), which takes in a date in “YY-MM-DD” format and calls get_public_holidays(year), then using prophet to train on years 2018-2023 of our synthetic data. There is also the addition of regressors such as ‘Events_or_Holidays’, and 'Day_of_Week_Monday', …, 'Day_of_Week_Sunday' from the dataset. We set the prophet growth to logistic to prevent non-negative forecasts. 
3. This outputs a 1-week hourly customer occupancy forecast in the form of a dataframe. The “ds” column is the timestamp, while the “yhat” column is the customer occupancy (Figure 2.3.2.2). 

![image](https://github.com/meganlimjy02/DSA3101-Team-404/assets/156450157/9e4a26ab-3135-4077-997f-35b978a206c7)

Figure 2.3.2.2: Example output of customer occupancy forecast from prophet

4. There are other conditions to be considered before manpower allocation, and that is resource availability. Through the front-end S.O.R.T app, we are able to store the IDs of the service staff team, their roles, their salaries, and staff availability into a database through user inputs. These are done through helper functions that call to a database known as “mydatabase”, from two collections, “users” and “availability” (Figure 2.3.2.5).

* get_staff_availabilities(): Extracts data from the availability collection, which stores the shifts that staff are available for work after their selection from the Front-End app
* get_usernames(): Extracts the current service staff team from the users collection
* calculate_salaries(): Extracts and maps salaries based on the roles of the current service staff team from the users collection
* find_managers(): Extracts the current managers from the users collection

5. Through the above steps, the model can now take in customer occupancy and resource availability as conditions before running generate_timetable(start_date).
6. As mentioned in 2.3.1, the intermediate step before generate_timetable(start_date) is to determine the optimal number of staff required in a shift so as to minimize over or undersupply. This is done using pyworkforce. We assumed that every 25 customers would require 1 service staff to infer the number of staff required at every hour. We then indicated the timings of the shifts in a binary format, as well as specify other constraints mentioned under pyworkforce in 2.3.1. These are our parameters for the pyworkforce optimization. Unfortunately, we realized that pyworkforce does not always give the lowest number of total resources (known as ‘cost’ in pyworkforce) despite the shiftwise optimization using MinAbsDifference due to possible different combinations. Thus, we have an internal function, solve_with_retries() to ensure that the total resources is the least, apart from shiftwise optimisation. This produces a list of dictionaries specifying the ideal number of staff in a shift (Figure 2.3.2.3).

![Scheduling](https://github.com/meganlimjy02/DSA3101-Team-404/assets/156450157/1a541cdc-5c3d-413d-9db4-b3e30ebd0376)

Figure 2.3.2.3: Example output from pyworkforce. Resources=No. of staff required in a shift, with ‘day 0’ and ‘shift_1’ indicating Monday first shift up to ‘day 6’ and ‘shift_2’ indicating Sunday second shift. Status optimal means a solution can be found.

7. Time to run generate_timetable(start_date). The function first initializes the headers of the timetable for the week, before retrieving the service staff team using get_usernames(). The ‘shiftrequirements’ takes in the input from step 7 such that gurobipy understands the number of staff needed per shift. Afterwards, the availability of staff is set up using a dataframe and the function get_staff_availabilities(). Managers and non-managers are differentiated using find_managers(), and the algorithm ensures that each shift has one manager present. We also ensured to limit the minimum and maximum working shifts of the staff as well. We then created a list of salaries mapped to their role using calculate_salaries(), and we assumed overtime pay to be 1.5x more. These constraints are added using ‘model.addConstr’. Variables such as working hours, worker availability and overtime are added using ‘model.addVar’, with the latter two variables being binary (‘yes=1’ and ‘no=0’). Finally, we used ‘model.setObjective(Cost)’ to set the cost as the objective function, which then allows for minimization under ‘model.optimize()’.
8. This takes about 5-10 minutes on average. The final output is a timetable and the manpower cost for the week, as shown in Figure 2.3.2.4.

![Screenshot 2024-04-22 154042](https://github.com/meganlimjy02/DSA3101-Team-404/assets/156450157/d454bf0e-333d-43df-ba52-ac792d094ca6)

Figure 2.3.2.4: Example output from gurobipy. Timetable and Cost in a tuple. The leftmost column is the Employee ID, and the rest of the columns indicate if the staff has to be present for the shift (1) or not (0) through binary notation.

This output is then posted to the Front-End through the use of Flask API. There are also other endpoints present in the python file which allow the Back-End to work seamlessly with the MongoDB database as well as the Front-End by enabling features such as login, user management and the storing of availability.


# Frontend
## Login
![image](https://github.com/meganlimjy02/DSA3101-Team-404/assets/88179473/0788392e-6d8a-4fd3-821a-7f1725fd9445)

Figure 2.3.2.4: Example output from pyworkforce. Resources=No. of staff required in a shift, with ‘day 0’ and ‘shift_1’ indicating Monday first shift up to ‘day 6’ and ‘shift_2’ indicating Sunday second shift. Status optimal means a solution can be found.
  

Navigate to the login tab corresponding to your role and enter your username and password to log in.  
*Staff: If you have forgotten your password, let a manager know and they will help you with resetting your password.
*Managers: To check your own personal schedule and update your next week schedule, log in through the staff tab and use the same username and password.

## For Staff: 
![image](https://github.com/meganlimjy02/DSA3101-Team-404/assets/88179473/3326c521-faf3-4ed1-84a9-c3b6f85a058b)

Figure 2.3.2.5: Example output from pyworkforce. Resources=No. of staff required in a shift, with ‘day 0’ and ‘shift_1’ indicating Monday first shift up to ‘day 6’ and ‘shift_2’ indicating Sunday second shift. Status optimal means a solution can be found.


### Checking this week's schedule
**s1** shows your schedule for this week. The color that is filled in represents the type of shift that you are working. For example, the cell that is filled with blue under the _Mon_ column and _Night_ row means that you are scheduled to work during the Monday night shift.

### Inputting next week's availability
**s2** is a table for you to edit your work availability for next week. Click on the boxes for which shifts you are free to work, then click the submit button. You may re-edit the table anytime **until the Friday of every week**, after which you will not be able to change your availability anymore.  
**Please note** that this table is only for indicating which shifts you can work, and is not representative of your next week schedule. Your schedule for next week will be updated under **s1** on Sunday night.

### Checking number of shifts worked
You may keep track of the number of shifts you have worked throughout the week with **s3**.  
**s4** shows you the total number of shifts you have worked per week for the past 6 weeks.

## For Management:
![image](https://github.com/meganlimjy02/DSA3101-Team-404/assets/133642429/2f43d7dc-1ab1-4a84-9587-b3f5b0d29fab)

Figure 2.3.2.6: Screenshot of the management page.


Once directed into the management page, there is an overview of the employee shifts scheduled for the week. The shifts are categorized into "Mon1", which represents Monday's first shift, "Mon2", for Monday's second shift and so on. Within this interface, managers can easily discern which employees are scheduled for each shift. The legend chart further clarifies what each cell indicates: the yellow shaded cells indicate the day shift, the blue cells indicate night shift and gray denotes a day off. 

![image](https://github.com/meganlimjy02/DSA3101-Team-404/assets/133642429/19e89649-ef4e-48a4-ab70-8832b7f11f0f)

Figure 2.3.2.7: Image of the "Refreshing" pop up

To facilitate the updating of the schedule, the refresh button, when clicked, will show that it is currently refreshing and will be deactivated until the new schedule is generated and loaded. This is useful for the manager to be assured that the scheduling algorithm is working, especially since during our tests, schedule generation can take up to 15 minutes. The new schedule will be generated based on the availability of each staff for the current week, which is what each staff would have submitted in their own accounts the week before.

More data on manpower cost is neatly contained above the schedule. In this section, managers can easily track the total expenditure on staff for the week, as well as the number of unique staff members scheduled to work during this period. Managers will be able to monitor and analyze their labor costs, allowing them to stay within budget and be aware of the total expenditure on staff and the number of unique staff members scheduled to work for the week.

### Managing Accounts

![image](https://github.com/meganlimjy02/DSA3101-Team-404/assets/133642429/26856792-4404-44cf-a84b-4c68aa2a7480)
![image](https://github.com/meganlimjy02/DSA3101-Team-404/assets/133642429/4e351676-cd20-43c0-84ba-d62d99c78f04)

Figure 2.3.2.8: Screenshot of the Account management page and Add/remove page


The ‘Manage Accounts’ button leads managers to the account management dashboard. This extra dashboard enables scalability of the workforce, and allows managers to create new accounts for incoming staff or delete accounts for individuals who are no longer working within the organization. This feature is restricted to managerial personnel only. By doing so, it helps to maintain control over its user accounts and upholds security and privacy protocols., ensuring compliance with internal policies and regulatory requirements. 

