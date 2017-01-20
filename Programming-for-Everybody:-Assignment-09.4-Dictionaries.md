###Python Data Structures

9.4 Write a program to read through the mbox-short.txt and figure out who has the sent the greatest number of mail messages. The program looks for 'From ' lines and takes the second word of those lines as the person who sent the mail. The program creates a Python dictionary that maps the sender's mail address to a count of the number of times they appear in the file. After the dictionary is produced, the program reads through the dictionary using a maximum loop to find the most prolific committer.

    fname = raw_input("Enter file name: ")
    if len(fname) < 1 : fname = "mbox-short.txt"

    FinalList = list()           #Sets up empty list to be used later to concatenate all emails into one list
    counts = dict()              #Sets up an empty dictionary to be used later to count the number of emails from each   
                                 #person

    fh = open(fname)
    for line in fh:
        line = line.rstrip()     #strips whitespace at the end of each line
        if not line.startswith('From '):continue
        words = line.split()
        words = words[1]         #grabs the second word in the line which is the email address
        FinalList.append(words)  #Take each tuple and convert it into one large list called FinalList
    
    for name in FinalList:
        counts[name] = counts.get(name,0) + 1

    maxValue = None
    maxKey = None

    #Loops through dictionary to find the max Value within
    #the dicitonary

    for Key,Value in counts.items() :
      if Value > maxValue:
          maxValue = Value
          maxKey = Key   

    print maxKey, maxValue