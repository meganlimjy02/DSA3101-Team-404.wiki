# Model: Testing

By running the file “Model_Evaluation.py”, one can test the customer occupancy predictions of the prophet model as the file outputs the R-squared and Mean Absolute Percentage Error (MAPE). Years 2018-2022 are reserved for training, and 2023 for testing. This file should take a few minutes to run.

If this solution is improved and eventually operationalized, ensure that the model refreshes regularly with new data and recalibrates based on performance drifts to maintain and improve performance.

# Model: Evaluation

We would first like to remind readers that our data is synthetic and built on assumptions. Our model could perform differently when trained and tested on real data and trends. If time permitted, our group would have liked to learn and improve on the points mentioned.

A high R2 value indicates that the model captures a large proportion of the variability and time series patterns in the data, suggesting a good fit between the observed and forecasted values. Our model had a R2 value of **0.76**, indicating some predictive power.  A lower MAPE indicates higher accuracy as it is measuring the relative difference between the forecasted value and the absolute value. MAPE was relatively decent at a value of **18.36%**. Using R-squared and MAPE together provides a comprehensive evaluation of our forecast, assessing both the overall goodness of fit and the accuracy of predictions. As our model aims to optimize F&B service manpower through resource allocation and cost minimization, the success of business operations could be very sensitive to any inefficiencies in predictions. Thus, we recognise that there is still much room for improvement after obtaining our R-squared and MAPE.

We believe that there are insufficient regressors. While we had regressors such as Event_or_Holiday and the seven Day_of_Week regressors, there are many more regressors related to customer behavior that can be considered. For example, Weather, Economy, Performances, MFLG Promotions etc. If a real dataset is able to contain such information, we believe that the model can improve significantly.

Moreover, we could improve on the Event_or_Holiday regressor To increase the model’s robustness, get_dummies() could be used on the Event_or_Holiday column in our dataset to come up with event-specific indicator variables (e.g. Chinese New Year, Deepavali, Hari Raya) instead of a general binary indicator of just Event: ‘Yes’ or ‘No’. In real life, different holidays would also lead to varying crowds, and while our synthetic dataset assumed a strict increase, a decrease in customers could occur instead for certain holidays. However, this would require a larger generated dataset for sufficient training. As MFLG is a tourist destination, the model might improve if international holidays were considered as well. 

More technical improvements we did not manage to carry out would be hyperparameter tuning, cross-validation and ensembling. We were not able to fully test out all the parameters in our customer forecast and scheduling algorithms to obtain the ideal combinations. If we used cross-validation, we might be able to attain a broader outlook at the model’s performance across different times and conditions. Machine learning models like XGBoost or neural networks, in conjunction with Prophet, might capture complex nonlinear relationships better.

# Model: Other Failings

* If this project was to be deployed, there must be more meetings with MFLG staff to understand the site/ restaurant-specific regressors and parameters. There should also be at least a few years worth of data available for proper training.
* Lack of flexibility in the gurobipy portion as we defined the timetable to begin on a Monday, and end on a Sunday as per MFLG’s practice, but this reduces applicability in other scenarios.
* For deployment, a commercial gurobipy license must be purchased for production use.

# Dashboard: Evaluation
As mentioned above, we will need direct feedback from MFLG staff to further improve the dashboard's usability and functionality. However, there are core issues that we have yet to resolve.

### Colour scheme

Although the current colour scheme of blue and yellow representing night and day respectively is appropriate, users with specific colour blindness might have issues distinguishing between the 2 colours, making it difficult for them to utilise the interface. This can be rectified by offering alternative colour scheme preferences that is saved for each account, but further research into what these alternative colour schemes should be is needed before implementation.

### Additional functionalities

As the current interfaces are designed with only its current features in mind, the addition of multiple functions to it might result in a cluttered appearance and increase difficulty during navigation. An implementation of a main hub will ideally help resolve in navigation issues, but more documentation will be required to explain the main hub of each interface.