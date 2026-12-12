# Digital-Signal-Processing--FIR-BAND-PASS-FILTER-DESIGN
## AIM:
To generate design of Band Pass FIR digital filter using Window.
## Software Required:
MAT LAB R2012.
## Algorithm:
Step 1: Open MATLAB and Write the program.

Step 2: Read the values of cut off frequency wc.

Step 2: Read the values of Order of the filter N.

Step 3: Find out the desired impulse response of the Band Pass filter Coefficient.

Step 4: Find out the windowing sequence.

Step 5: Plot the magnitude spectrum with x-label and y-label with suitable title.

Step 6: Terminate the program.

## PROGRAM: 
clc;
clear all;
close all;

wc1=input('Enter the value of wc1 = ');
wc2=input('Enter the value of wc2 = ');
N=input('Enter the value of N = ');

alpha=(N-1)/2;
eps=0.001;

% Band Pass Filter Coefficient
n=0:N-1;

hd=(sin(wc2*(n-alpha+eps))-sin(wc1*(n-alpha+eps)))./(pi*(n-alpha+eps));

% Bartlett Window Sequence
n=0:1:N-1;

wh=1-abs((n-alpha)/alpha);

% Band Pass Filter using Bartlett Window
hn=hd.*wh;

% Display Output
disp('hd = ');
disp(hd);

disp('wh = ');
disp(wh);

disp('hn = ');
disp(hn);

% Plot the Band Pass Filter
w=0:0.01:pi;

h=freqz(hn,1,w);

figure;
plot(w/pi,abs(h),'b');

xlabel('Normalised Frequency');
ylabel('Magnitude');
title('Band Pass Filter using Bartlett Window');

grid on;
## OUTPUT:
## Bandpass FIR filter using Bartlett window
<img width="1912" height="1077" alt="Screenshot 2026-12-10 134416" src="https://github.com/user-attachments/assets/73168041-15cd-49ec-9530-5adc18d4c72d" />

## RESULT:
<img width="1599" height="590" alt="image" src="https://github.com/user-attachments/assets/8177527d-6f07-4468-a632-9c2b491ac26e" />
