### **Writing CSV Files**

Writing data to CSV files can be done using various tools and programming languages. Here are some common methods:

## Using Excel
1. Enter the data in the spreadsheet.
2. Click on "File" > "Save As".
3. Choose "CSV (Comma delimited)" as the file format.

## Using Python (pandas library)
```python
import pandas as pd

# Create a DataFrame
data = {'Name': ['Alice', 'Bob'], 'Age': [25, 30]}
df = pd.DataFrame(data)

# Save DataFrame to CSV file
df.to_csv('file.csv', index=False)
```
# Using Command Line (Linux/Mac)
```# Write data to CSV file
echo "Name,Age\nAlice,25\nBob,30" > file.csv
```
Next, we will discuss common issues and tips for working with CSV files.