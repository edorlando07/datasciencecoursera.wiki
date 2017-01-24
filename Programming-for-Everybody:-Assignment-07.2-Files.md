###Python Data Structures

7.2 Write a program that prompts for a file name, then opens that file and reads through the file, looking for lines of the form:  

X-DSPAM-Confidence:    0.8475  

Count these lines and extract the floating point values from each of the lines and compute the average of those values and produce an output as shown below. Do not use the sum() function or a variable named sum in your solution.
You can download the sample data at http://www.pythonlearn.com/code/mbox-short.txt when you are testing below enter mbox-short.txt as the file name.  

Use the file name mbox-short.txt as the file name  

    fname = raw_input("Enter file name: ")
    fh = open(fname)

    count = 0
    total = 0

    for line in fh:
        line = line.rstrip()
        if not line.startswith("X-DSPAM-Confidence:") : continue
        atpos = line.find(':')
        line = line[atpos+2 :atpos+8]
        line = float(line)
        count = count + 1      ##starts the count of lines in the stripped down version  
        total = total + line   ##starts the running sum of the lines

    average = total/count
    
    print "Average spam confidence: " + str(average)

A sample of the file structure is listed below:


