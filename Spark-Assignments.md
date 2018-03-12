# RDD
### WordCount
    a) Create a sample text file with some sample data
    b) Write a program to count total no of words in each line of the file

### Filter
1. Movie filter
   * Read 'movie' csv in an RDD.
   * Filter all the movies directed by 'Robert Wise' and show the output on the screen.
   * you can get the movie.csv file from Dataset folder
  
2. Number filter
   * Create an RDD with integer array
   * Write a program to filter the even number and print on the screen



***

# Pair RDD

1. ### First Character occurrences

      Write a program to find the number of occurrences of first character in each word of a file
      e.g. in the below statement
      With over 100 prestigeous awards to our credit and expertise perfected over 48 years.
      ### Output
      (W, 1)
      (o, 3)
      (p,1) 
      (a,2) ........ likewise

Use "Shakespeare.txt" file from DataSet folder as an input file

2. ### Maximum Party Complaints

     a) Use PartyComplaints.csv file from DataSet folder as an input file
     b) Write a program to find the party who is having maximum number of complaints



***

# DataFrame

    a) Write a spark program to get top 3 crime types based on the number of incidents happened area wise.
    b) Input file : crimes.csv
    c) File is uploaded to Dataset folder


***
# Other

### Stock

The file stock.csv contains a daily closing price of a few stocks.

	- Load this file as a DataFrame / DataSet / RDD
	- Compute the average daily return of every stock for each date. Print the result in the below format
	----------------------------------------------------------------------
	Date			Average_Return
	----------------------------------------------------------------------
	yyyy-MM-dd		Return of all stocks on 
				that date
	----------------------------------------------------------------------



### Late payment

    a) Give me the details of the customers who have record of making late payment for last 3 consecutive months.
    b) Give me the details of the customers who have have been making payment on time for last 1 year.
    c) File loan.csv is under Dataset folder



### Sentiment Analysis

File "Amazon_Cells_Labelled.txt" contains all the sentiment sentences which contains various positive and negative statements

Give me the approximate number of positive and negative statements in this file