# Flow Chart


# Backend




# Frontend
## Login
![image](https://github.com/meganlimjy02/DSA3101-Team-404/assets/88179473/0788392e-6d8a-4fd3-821a-7f1725fd9445)  

Navigate to the login tab corresponding to your role and enter your username and password to log in.  
*Staff: If you have forgotten your password, let a manager know and they will help you with resetting your password.
*Managers: To check your own personal schedule and update your next week schedule, log in through the staff tab and use the same username and password.

## For Staff: 
![image](https://github.com/meganlimjy02/DSA3101-Team-404/assets/88179473/3326c521-faf3-4ed1-84a9-c3b6f85a058b)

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

Once directed into the management page, there is an overview of the employee shifts scheduled for the week. The shifts are categorized into "Mon1", which represents Monday's first shift, "Mon2", for Monday's second shift and so on. Within this interface, managers can easily discern which employees are scheduled for each shift. The legend chart further clarifies what each cell indicates: the yellow shaded cells indicate the day shift, the blue cells indicate night shift and gray denotes a day off. 

![image](https://github.com/meganlimjy02/DSA3101-Team-404/assets/133642429/19e89649-ef4e-48a4-ab70-8832b7f11f0f)
To facilitate the updating of the schedule, the refresh button, when clicked, will show that it is currently refreshing and will be deactivated until the new schedule is generated and loaded. This is useful for the manager to be assured that the scheduling algorithm is working, especially since during our tests, schedule generation can take up to 15 minutes. The new schedule will be generated based on the availability of each staff for the current week, which is what each staff would have submitted in their own accounts the week before.

More data on manpower cost is neatly contained above the schedule. In this section, managers can easily track the total expenditure on staff for the week, as well as the number of unique staff members scheduled to work during this period. Managers will be able to monitor and analyze their labor costs, allowing them to stay within budget and be aware of the total expenditure on staff and the number of unique staff members scheduled to work for the week.

### Managing Accounts

![image](https://github.com/meganlimjy02/DSA3101-Team-404/assets/133642429/26856792-4404-44cf-a84b-4c68aa2a7480)
![image](https://github.com/meganlimjy02/DSA3101-Team-404/assets/133642429/4e351676-cd20-43c0-84ba-d62d99c78f04)

The ‘Manage Accounts’ button leads managers to the account management dashboard. This extra dashboard enables scalability of the workforce, and allows managers to create new accounts for incoming staff or delete accounts for individuals who are no longer working within the organization. This feature is restricted to managerial personnel only. By doing so, it helps to maintain control over its user accounts and upholds security and privacy protocols., ensuring compliance with internal policies and regulatory requirements. 




# Deployment through Docker