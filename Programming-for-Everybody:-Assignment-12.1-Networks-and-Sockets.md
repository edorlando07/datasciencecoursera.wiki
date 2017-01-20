###Using Python to Access Web Data

Exploring the HyperText Transport Protocol  

You are to retrieve the following document using the HTTP protocol in a way that you can examine the HTTP Response headers.

    http://data.pr4e.org/intro-short.txt
    There are three ways that you might retrieve this web page and 
    look at the response headers:

Preferred: Modify the socket1.py program to retrieve the above URL and print out the headers and data. Make sure to change the code to retrieve the above URL - the values are different for each URL.  

Open the URL in a web browser with a developer console or FireBug and manually examine the headers that are returned.
Use the telnet program as shown in lecture to retrieve the headers and content.
Enter the header values in each of the fields below and press "Submit".

# Actual file = http://python-data.dr-chuck.net/comments_340272.html
# Note - this code must run in Python 2.x and you must download
# http://www.pythonlearn.com/code/BeautifulSoup.py
# Into the same folder as this program

    
    from bs4 import BeautifulSoup
    import urllib
    import re

    url = raw_input('Enter - ')
    html = urllib.urlopen(url).read()

    soup = BeautifulSoup(html)

    #retrieve anchor tags with initials 'td'
    tags = soup('td')

    total = 0
    for tag in tags:
        line = str(tag)
        x = re.findall('[0-9]+',line)
        if len(x) > 0:
            for item in x:
                total = int(item) + total

    print(total) 