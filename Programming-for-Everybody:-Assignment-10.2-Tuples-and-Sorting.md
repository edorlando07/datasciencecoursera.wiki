###Python Data Structures

10.2 Write a program to read through the mbox-short.txt and figure out the distribution by hour of the day for each of the messages. You can pull the hour out from the 'From ' line by finding the time and then splitting the string a second time using a colon.  

From stephen.marquard@uct.ac.za Sat Jan  5 09:14:16 2008  

Once you have accumulated the counts for each hour, print out the counts, sorted by hour as shown below.

    fname = raw_input("Enter file name: ")
    if len(fname) < 1 : fname = "mbox-short.txt"

    counts = dict()

    fh = open(fname)
    for line in fh:

        #strips whitespace at the end of each line
        line = line.rstrip()
        if not line.startswith('From '):continue
        words = line.split()

        #grabs the 5th word in the line which is the email address
        words = words[5]
        hour = words.split(":")
        hour = hour[0]

        counts[hour] = counts.get(hour,0) + 1

    for key in sorted(counts):
        print key, counts[key]