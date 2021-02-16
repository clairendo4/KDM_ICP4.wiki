 **Spark Transformations and Actions**
**Introduction:**
In this ICP, we will perform some basic Transformations and Actions on a dataset provided. Transformations are functions that produce a new RDD from the existing RDD and they are lazy and they get executed when we apply an action.Actions rely on the output of transformations for their input


**1. Transformations**
**a) Filter**: In this First action, we are using the filter function to show only the records for those who pay with electronic check and have one year contract

![picture1](https://github.com/clairendo4/KDM_ICP5/blob/main/Filter%20transformation.png)

b) Here , we are showing two columns(contract, and totalcharges) where we are only showing contracts that cost more than $500
![picture2](https://github.com/clairendo4/KDM_ICP5/blob/main/filter2%20and%20less%20than.png)
**c)Groupby:** telling spark to group my data by customer ID and internetservice and i am getting the maximum charge for each internetservice and customer that pays for it. We notice here that we are using both an action and transformation; Groupby and max.
![picture3](https://github.com/clairendo4/KDM_ICP5/blob/main/groupby.png)
**d) Join; **With this task, i am using the join function to join my new dataframe which showed us the maximum totalcharges for each internetservice and customerID with the original dataframe. I used alias function here to give a name to the maximum totalcharges column instead of max(totalcharges), we just have totalcharges
![picture4](https://github.com/clairendo4/KDM_ICP5/blob/main/Join.png)

**c) Sort** For this next query, we are going to use a sort to we can display the results in ascending order payment method
![picture5](https://github.com/clairendo4/KDM_ICP5/blob/main/sort.png)

f) Now we are tryin to filter the totalcharges column and only show records whose totalcharge is above $1500 by using the > sign and we will be sorting this in ascending order
![pic5](https://github.com/clairendo4/KDM_ICP5/blob/main/greater%20than%20500.png)
**g) Orderby: **The orderby function is similar to sortby, orderby is telling the function to sort the column monthlycharges in a descending order. This can be helpful if we want to know the top highest amounts on the monthly charges column for our dataset
![pic6](https://github.com/clairendo4/KDM_ICP5/blob/main/orderby.png)

**f) Sortwithpartition** was used for this part to sort two columns at the same time. For this case, we displaying our dataset while sorting it with respect to the multiplelines and dependents column in an descending order. This will show us first the records that say yes for this two columns
![pic7](https://github.com/clairendo4/KDM_ICP5/blob/main/sortwith%20partition.png)
**g) Map and Flatmap**
The map function iterates over every line in RDD and split into new RDD. Using map() transformation we take in any function, and that function is applied to every element of RDD see below
flatMap() transformation flattens the RDD after applying the function and returns a new RDD. On the below example, first, it splits each record by space in an RDD and finally flattens it. Resulting RDD consists of a single word on each record.
![pic8](https://github.com/clairendo4/KDM_ICP4/blob/main/map.png)
Flatmap
![picture5](https://github.com/clairendo4/KDM_ICP4/blob/main/flatmap.png)


**2. Actions**
**a) First:** This Action will show us the top row of all columns in the dataset

b) Collect: This Action shows the elements of our column PaymentMethod as an array to the driver node. From the code, i showed an example of how the show() command returns the result so we can see the difference; Collect() returns the results in a row format
![pic8](https://github.com/clairendo4/KDM_ICP4/blob/main/collect.png)
c) Count: This action will help us count the total number of records in the payment method column. we can also do this for the entire rdd. The second count query is counting the number of Null rows in the partner column
![count](https://github.com/clairendo4/KDM_ICP4/blob/main/count.png)
d)Take: With this action, we selected the internet service column and returned the first 20 elements in a row format
![take](https://github.com/clairendo4/KDM_ICP4/blob/main/take.png)
e) Min: using an aggregate function min, i will display the minimum monthly charge on the RDD
f) Sum: Displaying the sum of monthly charges on each contract

![MINANDSUM](https://github.com/clairendo4/KDM_ICP4/blob/main/min%20and%20sum.png)
g) Max: Let us show the maximum monthly charge and maximum total charge
![max](https://github.com/clairendo4/KDM_ICP4/blob/main/Max.png)
**- WHAT I LEARNED IN THIS ICP**
This was an interesting ICP as i learned about pyspark and how fast it can be compared to other libraries. I learned more on Transformations and Actions, transformations are lazy so they rely on actions to produce output. I learned how the actions show,collect and take display their results and i also learned that the take() action is mostly used on large datasets and consumes memory.

**-CHALLENGES FACED**
This was a pretty straight forward ICP, i only faced difficulty at the level of map and flatmap functions as my dataset was mostly numeric so i couldn't really show how these two functions work but i succeeded to make use of the internetservice column which had enough words for my function to split and flatten.

**LINK TO VIDEO**
https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=d4216410-773e-42fb-bf7e-acd10030a302
**SCREENSHOT OF GITHUB REPOSITORY**
![github](https://github.com/clairendo4/KDM_ICP4/blob/main/GITHUB.png)