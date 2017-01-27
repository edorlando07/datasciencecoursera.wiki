###Python Data Structures

10.2 Write a program to read through the mbox-short.txt and figure out the distribution by hour of the day for each of the messages. You can pull the hour out from the 'From ' line by finding the time and then splitting the string a second time using a colon.  

From stephen.marquard@uct.ac.za Sat Jan  5 09:14:16 2008  

Once you have accumulated the counts for each hour, print out the counts, sorted by hour as shown below.  

A sample section of the text file is listed below:  

    From stephen.marquard@uct.ac.za Sat Jan  5 09:14:16 2008
    Return-Path: <postmaster@collab.sakaiproject.org>
    Received: from murder (mail.umich.edu [141.211.14.90])
    	     by frankenstein.mail.umich.edu (Cyrus v2.3.8) with LMTPA;
	     Sat, 05 Jan 2008 09:14:16 -0500
    X-Sieve: CMU Sieve 2.3
    Received: from murder ([unix socket])
	     by mail.umich.edu (Cyrus v2.2.12) with LMTPA;
	     Sat, 05 Jan 2008 09:14:16 -0500
    Received: from holes.mr.itd.umich.edu (holes.mr.itd.umich.edu [141.211.14.79])
	    by flawless.mail.umich.edu () with ESMTP id m05EEFR1013674;
	    Sat, 5 Jan 2008 09:14:15 -0500
    Received: FROM paploo.uhi.ac.uk (app1.prod.collab.uhi.ac.uk [194.35.219.184])
	    BY holes.mr.itd.umich.edu ID 477F90B0.2DB2F.12494 ; 
	    5 Jan 2008 09:14:10 -0500
    Received: from paploo.uhi.ac.uk (localhost [127.0.0.1])
	   by paploo.uhi.ac.uk (Postfix) with ESMTP id 5F919BC2F2;
	   Sat,  5 Jan 2008 14:10:05 +0000 (GMT)
    Message-ID: <200801051412.m05ECIaH010327@nakamura.uits.iupui.edu>
    Mime-Version: 1.0
    Content-Transfer-Encoding: 7bit
    Received: from prod.collab.uhi.ac.uk ([194.35.219.182])
              by paploo.uhi.ac.uk (JAMES SMTP Server 2.1.3) with SMTP ID 899
              for <source@collab.sakaiproject.org>;
              Sat, 5 Jan 2008 14:09:50 +0000 (GMT)
    impl/impl/src/java/org/sakaiproject/content/impl
    X-Content-Type-Outer-Envelope: text/plain; charset=UTF-8
    X-Content-Type-Message-Body: text/plain; charset=UTF-8
    Content-Type: text/plain; charset=UTF-8
    X-DSPAM-Result: Innocent
    X-DSPAM-Processed: Sat Jan  5 09:14:16 2008
    X-DSPAM-Confidence: 0.8475
    X-DSPAM-Probability: 0.0000

    Details: http://source.sakaiproject.org/viewsvn/?view=rev&rev=39772  

The actual code is listed below:  

    fname = raw_input("Enter file name: ")
    if len(fname) < 1 : fname = "mbox-short.txt"

    counts = dict()

    fh = open(fname)
    for line in fh:

        line = line.rstrip()                     #strips whitespace at the end of each line
        if not line.startswith('From '):continue #if line starts with 'From ' it will perform
                                                 #the rest of the code.
        words = line.split()                     #splits up each word in each line  

If words was printed now, the output would include the following:  

    Enter file name: mbox-short.txt
    ['From', 'cwen@iupui.edu', 'Thu', 'Jan', '3', '16:23:48', '2008']  

The rest of the code is continued below  

        words = words[5]                         #grabs the 5th word in the line which is the email address
        hour = words.split(":")
        hour = hour[0]

        counts[hour] = counts.get(hour,0) + 1

    for key in sorted(counts):
        print key, counts[key]