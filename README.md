# SIMULATION-OF-MEAN-AND-VARIANCE-USING-SCILAB
Simulation of Mean and Variance using SCILAB: This experiment involves generating a set of random data samples using SCILAB and calculating their mean and variance. It helps analyse the average value, data distribution, and deviation of samples from the mean.
# AIM: 
To write a program for mean, variance and cross correlation in SCILAB and verify the output. 
# EQUIPMENTS Needed 
 Computer with i3 Processor 
 SCI LAB 
# Algorithm 
1. Define the Function: Specify the function you want to simulate. For example, 
f(x)=sin⁡(x)f(x) = \sin(x)f(x)=sin(x) or any other function. 
2. Generate Sample Points: Decide on the range and the number of sample points. Generate 
these sample points within the desired range. 
3. Evaluate the Function: Compute the function values at each of these sample points. 
4. Compute Mean, Variance and Cross Correlation: Use Scilab's functions to calculate the 
mean and variance of the computed function values. 
5. Display Results: Output the computed mean variance and Cross Correlation
CODE:
clc;
clear;

// Input signals
X = [5 8 10 12 15];
Y = [2 4 6 8 10];

// Number of samples
N = length(X);

// Mean
mean_X = sum(X) / N;


// Variance
variance_X = sum((X - mean_X).^2) / N;


// Display only values
disp(mean_X);
disp(variance_X);

// Cross correlation
Rxy = xcorr(X, Y);

// Cross-correlation waveform
figure();
plot(Rxy);
xlabel("Lag");
ylabel("Cross Correlation");
title("Cross Correlation Waveform");
xgrid();
 
# PROCEDURE 
 Refer Algorithms and write code for the experiment. 
 Open SCILAB in System 
 Type your code in New Editor 
 Save the file 
 Execute the code 
 If any Error, correct it in code and execute again 
 Verify the generated results
# CALCULATION 

<img width="975" height="1600" alt="WhatsApp Image 2026-12-29 at 6 13 29 PM" src="https://github.com/user-attachments/assets/37f36b50-55f8-4aa9-97fc-b77010bfb9ee" />



MODEL GRAPH

<img width="1599" height="859" alt="WhatsApp Image 2026-12-29 at 7 41 35 PM" src="https://github.com/user-attachments/assets/807bee38-5fa8-435f-90f8-f7c47ddbc257" />

MARK SPLIT-UP:
<img width="1600" height="748" alt="WhatsApp Image 2026-12-30 at 2 30 25 PM" src="https://github.com/user-attachments/assets/db749dd8-e3b0-44da-ace6-8a5310a48586" />





# RESULT 
Hence, mean, variance, and correaltion are simulated and analysed using scilab software.
