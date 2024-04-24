# Flow Chart


# Backend




# Frontend
## 1. Login

## For Staff: 

(FE to add more steps on how to use features)



## For Management:

Once directed into the management page, there is an overview of the employee shifts scheduled for the week. The shifts are categorized into "Mon1", which represents Monday's first shift, "Mon2", for Monday's second shift and so on. Within this interface, managers can easily discern which employees are scheduled for each shift. The legend chart further clarifies what each cell indicates: the yellow shaded cells indicate the day shift, the blue cells indicate night shift and gray denotes a day off. 

To facilitate the updating of the schedule, the refresh button, when clicked, will show that it is currently refreshing and will be deactivated until the new schedule is generated and loaded. This is useful for the manager to be assured that the scheduling algorithm is working, especially since during our tests, schedule generation can take up to 15 minutes. The new schedule will be generated based on the availability of each staff for the current week, which is what each staff would have submitted in their own accounts the week before.

More data on manpower cost is neatly contained above the schedule. In this section, managers can easily track the total expenditure on staff for the week, as well as the number of unique staff members scheduled to work during this period. Managers will be able to monitor and analyze their labor costs, allowing them to stay within budget and be aware of the total expenditure on staff and the number of unique staff members scheduled to work for the week.



# Deployment through Docker