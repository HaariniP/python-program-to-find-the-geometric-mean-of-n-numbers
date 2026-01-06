# python-program-to-find-the-geometric-mean-of-n-numbers
c=0
p=1.0
count=int(input("Enter the number of values:"))
while(c<count):
    x=float(input("Enter a real number:"))
    c=c+1
    p=p*x
    gm=pow(p,1.0/count)
    print("The geomeric mean is:",gm)

output
Enter the number of values:58
Enter a real number:20
The geomeric mean is: 1.0530077114512877
Enter a real number:785
The geomeric mean is: 1.1812534704654418
Enter a real number:7896
The geomeric mean is: 1.3789222275775472
Enter a real number:86
The geomeric mean is: 1.4889948438071696
Enter a real number:643
The geomeric mean is: 1.6646028138022992
Enter a real number:908
The geomeric mean is: 1.8720269842459263
Enter a real number:543
The geomeric mean is: 2.0867183050285294
Enter a real number:897
The geomeric mean is: 2.3462486746222417
Enter a real number:45
The geomeric mean is: 2.5054036415792496
Enter a real number:890
The geomeric mean is: 2.8166264687191336
