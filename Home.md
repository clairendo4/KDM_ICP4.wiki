1. Spark Transformations and Actions
Introduction:
In this ICP, we will perform some basic Transformations and Actions on a dataset provided.
a) Filter: In this First action, we are using the filter function to show only the records for those who pay with electronic check and have one year contract

![picture1](https://github.com/clairendo4/KDM_ICP5/blob/main/Filter%20transformation.png)

b) Here , we are showing two columns(contract, and totalcharges) where we are only showing contracts that cost more than $500
![picture2](https://github.com/clairendo4/KDM_ICP5/blob/main/filter2%20and%20less%20than.png)
c)Groupby: telling spark to group my data by customer ID and internetservice and i am getting the maximum charge for each internetservice and customer that pays for it. We notice here that we are using both an action and transformation; Groupby and max.
![picture3](https://github.com/clairendo4/KDM_ICP5/blob/main/groupby.png)
d) Join; With this task, i am using the join function to join my new dataframe which showed us the maximum totalcharges for each internetservice and customerID with the original dataframe. I used alias function here to give a name to the maximum totalcharges column instead of max(totalcharges), we just have totalcharges