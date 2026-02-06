AIM:
Study of dictionary in python

THEORY: 

A dictionary in Python is a built-in data type used to store data in the form of key–value pairs.
Each key in a dictionary is unique and is used to access its corresponding value. Dictionaries are unordered, mutable, and do not allow duplicate keys.
If a duplicate key is given, the latest value overwrites the previous one.

Dictionaries are created using curly braces {}, where each key is separated from its value using a colon :

Operations Performed in the Program:

- Creation of Dictionary - A dictionary is created to store car details like brand, model, and year.

- Accessing Dictionary Elements - Values are accessed using keys with square brackets [] or the get() method.

- Handling Duplicate Keys - If the same key appears more than once, Python keeps the latest value.

- Finding Length of Dictionary - The len() function is used to find the number of key-value pairs.

- Checking Data Type - The type() function confirms that the data structure is a dictionary.

- Updating and Adding Elements - The update() method is used to add or modify key-value pairs.

- Retrieving Values - The values() method returns all values present in the dictionary.

- Removing Elements - The pop() method removes a specified key and its value.

ALGORITHM:

PROBLEM 1: Update the Price of a Given Product

1. Start

2. Create a dictionary containing product names as keys and prices as values

3. If a product name appears more than once, store only the latest price

4. Display the dictionary with updated product prices

5. Stop

PROBLEM 2: Search Student Marks Using Dictionary

1. Start

2. Create a dictionary containing student names as keys and their marks as values

3. Read the student name from the user

4. Search the entered name in the dictionary using the get() method

5. If the student name exists, display the corresponding marks

6. If the student name does not exist, display the message “student not found”

7. Stop

PROBLEM 3: Validate User Login Using Dictionary

1. Start

2. Create a dictionary containing usernames as keys and passwords as values

3. Read the username from the user

4. Read the password from the user

5. Retrieve the stored password for the entered username using the get() method

6. Compare the entered password with the stored password

7. If both match, display “Login Successful”

8. Otherwise, display “Invalid username or password”

9. Stop

PROBLEM 4: Find the Student with Highest Marks

1. Start

2. Create a dictionary containing student names as keys and their marks as values

3. Use the max() function with marks.get to find the key (student name) having the highest value (marks)

4. Store the name of the student with highest marks

5. Display the name of the topper

6. Display the marks scored by the topper

7. Stop

CONCLUSION:

This program demonstrates the use of Python dictionaries to store and manipulate data using key–value pairs.
It covers operations like updating values, searching data, validating user login, and finding the highest marks. Dictionaries provide fast and efficient data access, making them useful for real-world applications.
