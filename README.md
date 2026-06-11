# Advanced-Databases-Practicum
Question 6 

Scalar data types are basically basic variables that hold a single piece of data at a time. They don't have any complex internal parts. 

The first is VARCHAR2. We use this for storing text. It is really efficient because it only uses the exact amount of space the text needs. In our CLIENT table, we used things like VARCHAR2(100) to store names like Nathan. 

Next is NUMBER. This handles all our numeric data, whether they are whole numbers or decimals. For example, we used NUMBER(8,2) to store the exact trail cost like 750.00, and NUMBER(5) for the guide IDs. 

Then there is DATE. As the name suggests, this stores valid dates and times. We used the DATE type in the TRAIL_EVENT table to log exactly when the hikes are scheduled, like 05-JUL-2025. 

Another one is BOOLEAN. This stores true, false, or null values. It is super useful for logic checks in our PL/SQL code. For instance, in question 5, we used a Boolean variable called v_found to check if a client had any booked trails. 

Finally, there is CHAR. Unlike VARCHAR2, CHAR stores fixed-length text. If you set it to CHAR (1), it always takes up exactly 1 space, even if you leave it empty. We could use this if we added a simple Y or N column to track if a client signed their safety waiver. 

Question 7 

Exception handling is basically how we stop the database from completely crashing when something unexpected happens. Instead of breaking and showing the user a weird system error, we catch the error in the code and handle it smoothly, usually by showing a custom message that actually makes sense. 

Here are four predefined system exceptions we can link to our case study. 

1.NO_DATA_FOUND happens if a select query doesn't find any rows to return. For example, if we search the CLIENT table for client CL999, the system throws this error because that ID doesn't exist in our records. 

2.TOO_MANY_ROWS is the opposite. It happens when your query expects exactly one record but gets multiple back. If we tried to pull a single guide's name using where guide level = 7, the code would fail if multiple guides shared that exact level. 

3.DUP_VAL_ON_INDEX triggers when you try to insert a duplicate value into a primary key column. If someone tries to add a new client using the ID CL101, the system will block it because CL101 already belongs to Nathan Daniels. 

4.ZERO_DIVIDE happens when a mathematical calculation tries to divide by zero. If we wrote a query to find the cost per person by dividing the trail cost by the number of participants, it would crash here if a trail event was accidentally saved with 0 participants. 

 

Question 8 

the focus is on database security. It is really important that we don't just give every single employee full admin access to the system. Instead, we can lock things down using a few native Oracle tools. 

The first tool we can use is Role-Based Access Control, or RBAC for short. This lets us create specific user roles instead of having everyone share one general login. For example, we could give the guides a specific role that only has select privileges. This way, they can view their schedules in the TRAIL_EVENT table but can't change anything. A separate admin role would have the insert and update privileges needed to actually manage the CLIENT table. 

We can also use Row-Level Security, which is also known as a Virtual Private Database. This tool restricts data down to the specific row depending on who is actually logged in. So, if Guide 203, Owen, logs into the system, it forces a rule that only lets him see TRAIL_EVENT rows where the guide ID is 203. Everyone else's schedule stays completely hidden from him. 

Another great tool is Data Masking, using Oracle Data Safe. Our CLIENT table holds a lot of personal information like physical addresses and mobile numbers. We can use data masking to hide this sensitive info from lower-level staff when they query the database. For example, we could set the system to only show them the last four digits of a client's phone number, which really helps protect their privacy. 

Lastly, there is Oracle Audit Vault. We definitely need a reliable way to track who does what in the database. If someone logs in and maliciously changes a trail cost or deletes a client's booking, database auditing keeps a secure, unalterable log. It tells us exactly who ran the query, what time they did it, and what the exact query was. 

 

References 

Coronel, C. and Morris, S., 2018. Database Systems: Design, Implementation, and Management. 13th ed. Boston: Cengage Learning. 

Feuerstein, S. and Pribyl, B., 2014. Oracle PL÷SQL Programming. 6th ed. Sebastopol: O'Reilly Media. 

Oracle, 2023. Database PL÷SQL Language Reference, 19c. Redwood Shores: Oracle Corporation. 

Oracle, 2023. Oracle Database Security Guide, 19c. Redwood Shores: Oracle Corporation. 

Silberschatz, A., Korth, H.F. and Sudarshan, S., 2019. Database System Concepts. 7th ed. New York: McGraw-Hill Education.
