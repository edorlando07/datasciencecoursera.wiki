###Parsing HTML with Beautiful Soup

    import urllib
    from BeautifulSoup import *

    url = raw_input('Enter website: ')

    html = urllib.urlopen(url).read()
    soup = BeautifulSoup(html)

    # Retrieve a list of anchor tags
    # Each tag is like a dictionary of HTML attributes
    # "a" is just an example of an anchor tag.  They
    # could be "b", "p", "c", etc.

    tags = soup('a')


    for tag in tags:                 #loops through entire
        print tag.get('href', None)  #page finding all the 
                                     #anchor tags
