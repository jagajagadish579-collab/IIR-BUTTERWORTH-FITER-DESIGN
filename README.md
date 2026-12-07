# EXP 3 : IIR-BUTTERWORTH-FITER-DESIGN

## AIM: 

 To design an IIR Butterworth filter  using SCILAB. 

## APPARATUS REQUIRED: 
PC installed with SCILAB. 

## PROGRAM (LPF): 

clc;
clear;
close;

wp = input("Enter the pass band frequency (Radians) = ");
ws = input("Enter the stop band frequency (Radians) = ");
alphap = input("Enter the pass band attenuation (dB) = ");
alphas = input("Enter the stop band attenuation (dB) = ");
T = input("Enter the value of Sampling Time = ");

omegap = (2/T)*tan(wp/2);
disp(omegap, "Prewarped pass band frequency = ");

omegas = (2/T)*tan(ws/2);
disp(omegas, "Prewarped stop band frequency = ");

N = log10((10^(0.1*alphas)-1)/(10^(0.1*alphap)-1)) / ..
    (2*log10(omegas/omegap));

N = ceil(N);

disp(N, "Order of the filter = ");

omegac = omegap / ((10^(0.1*alphap)-1)^(1/(2*N)));

disp(omegac, "Cut-off frequency = ");

disp("Normalized analog LPF transfer function");

hs_normalised = analpf(N,'butt',[0,0],1);

disp(hs_normalised);

disp("Analog LPF transfer function");

hs = analpf(N,'butt',[0,0],omegac);

disp(hs);

z = poly(0,'z');

H2 = horner(hs,(2/T)*((z-1)/(z+1)));

disp("Digital LPF transfer function H(z) = ");
disp(H2);

w = 0:%pi/512:%pi;
Hw = zeros(1,length(w));

for k = 1:length(w)
    Hw(k) = abs(horner(H2,exp(%i*w(k))));
end

plot(w/%pi,Hw);

xlabel("Normalized Digital Frequency (w/pi)");
ylabel("Magnitude");
title("Frequency Response of Butterworth IIR LPF");
xgrid();

## calculations;



## OUTPUT (LPF) :  
<img width="1600" height="540" alt="image" src="https://github.com/user-attachments/assets/6078a30a-7198-4b6a-95de-39dce5d60f59" />

## RESULT: 
Thus design of Butterworth low  pass IIR filter  waveforms were platted and output was verified.
