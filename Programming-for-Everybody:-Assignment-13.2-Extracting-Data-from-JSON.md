###Using Python to Access Web Data

Extracting Data from JSON

In this assignment you will write a Python program somewhat similar to http://www.pythonlearn.com/code/json2.py. The program will prompt for a URL, read the JSON data from that URL using urllib and then parse and extract the comment counts from the JSON data, compute the sum of the numbers in the file and enter the sum below:  

We provide two files for this assignment. One is a sample file where we give you the sum for your testing and the other is the actual data you need to process for the assignment.

    Sample data: http://python-data.dr-chuck.net/comments_42.json (Sum=2553)
    Actual data: http://python-data.dr-chuck.net/comments_340273.json (Sum ends with 65)

You do not need to save these files to your folder since your program will read the data directly from the URL. Note: Each student will have a distinct data url for the assignment - so only use your own data url for analysis.  

Data Format
The data consists of a number of names and comment counts in JSON as follows:

    {
      comments: [
        {
          name: "Matthias"
          count: 97
        },
        {
          name: "Geomer"
          count: 97
        }
        ...
      ]
    }


###Actual Code
    import json
    import urllib

    finaltotal = list()

    serviceurl = 'http://python-data.dr-chuck.net/comments_340273.json'
    uh = urllib.urlopen(serviceurl)

    #extraction of the data
    data = uh.read()
    print 'Retreived',len(data),'characters'

    #loads data into a dictionary
    info = json.loads(data)

    total = 0

    for item in info['comments']:
        total = int(item['count'])
        finaltotal.append(total)

    print sum(finaltotal)