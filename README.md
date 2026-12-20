
# EXPT.NO.5	SIMULATION OF MEAN AND VARIANCE USING SCILAB
# AIM:
To write a program for mean, variance and cross correlation in SCILAB and verify the output.

# EQUIPMENTS Needed

●	Computer with i3 Processor

●	SCI LAB


# Algorithm
1.	Define	the	Function:	Specify the	function	you	want	to	simulate.	For	example, f(x)=sin⁡(x)f(x) = \sin(x)f(x)=sin(x) or any other function.
2.	Generate Sample Points: Decide on the range and the number of sample points. Generate these sample points within the desired range.
3.	Evaluate the Function: Compute the function values at each of these sample points.
4.	Compute Mean, Variance and Cross Correlation: Use Scilab's functions to calculate the mean and variance of the computed function values.
5.	Display Results: Output the computed mean variance and Cross Correlation PROCEDURE
●	Refer Algorithms and write code for the experiment.
●	Open SCILAB in System
●	Type your code in New Editor
●	Save the file
●	Execute the code
●	If any Error, correct it in code and execute again
●	Verify the generated results


# PROGRAM:
```
function X=f(x)
    z=4*(1-x)^2;  
    X=x*z;
endfunction
a=0;
b=1;
EX=intg(a,b,f);  
function Y=c(y)
    z=4*(1-y)^2; 
    Y=y*z;
endfunction
EY=intg(a,b,c);  
disp(EX,"i) Mean of X =");
disp(EY,"Mean of Y =");
function X=g(x)
    z=4*(1-x)^2;  
    X=x^2*z;
endfunction
EX2=intg(a,b,g);
function Y=h(y)
    z=4*(1-y)^2;  
    Y=y^2*z;
endfunction
EY2=intg(a,b,h);
vX2=EX2-(EX)^2; 
vY2=EY2-(EY)^2; 
disp(vX2,"ii) Variance of X =");
disp(vY2,"Variance of Y =");
x=input("Type in the reference sequence = ");
y=input("Type in the second sequence = ");
n1=max(size(y))-1;
n2=max(size(x))-1;
r=corr(x,y,n1);
plot2d3(r);
xtitle("Cross Correlation","Lag","Correlation");

```
# CALCULATION:
<img width="1461" height="1600" alt="2597e4c0-3822-49bc-a4d9-e83d73ccbae0" src="https://github.com/user-attachments/assets/8d35f05d-bed0-4135-89be-a96739c4023d" />

<img width="1080" height="1557" alt="e62d12c4-0f04-4c47-81c4-6c38f29e1d07" src="https://github.com/user-attachments/assets/bac9146d-572e-46c0-8717-bb627a3a7dba" />
<img width="1080" height="1550" alt="d5595ead-2ade-4a83-9c6a-c0ae98715d66" src="https://github.com/user-attachments/assets/9562f2c3-aaa0-412f-91b8-2470fe29b527" />
<img width="1080" height="1427" alt="53a90242-423e-4108-86a4-760f804d4baa" src="https://github.com/user-attachments/assets/e71f6c0c-0462-487f-bef7-dfe52cbc5a10" />
<img width="1080" height="1582" alt="793ef1e9-322b-44df-af2c-e29ab12ec9c6" src="https://github.com/user-attachments/assets/0cac7e98-384c-44bf-8890-7aeb8fdfb919" />





# OUTPUT

 <img width="755" height="717" alt="image" src="https://github.com/user-attachments/assets/8813bd56-0d2c-4e5f-a534-1879f4c1700b" />
<img width="1030" height="560" alt="image" src="https://github.com/user-attachments/assets/a202b400-18ec-4cab-a330-b50924d3461d" />








# RESULT:
Thus the mean , variance and cross correlation are executed in Scilab and output is verified. 
