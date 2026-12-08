# IIR-FILTER-DESIGN
# EXP 3 A: DESIGN OF LOW PASS BUTTERWORTH FILTER USING BILINEAR TRANSFORMATION TECHNIQUE

# AIM: 

# To perform design of Butterworth Filter Using Impulse Invariant and Bilinear Transformation Techniques using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 
clc; clear; close;

wp = input("Enter the pass band frequency (radians) = 1");

ws = input("Enter the stop band frequency (radians) = 1 ");

alphap = input("Enter the pass band attenuation (dB) = 1");

alphas = input("Enter the stop band attenuation (dB) = 1");

T = input("Enter the value of sampling time = 1 ");

omegaap = (2/T)*tan(wp/2);

disp(omegaap, "Pre-warped pass band frequency = ");

omegaas = (2/T)*tan(ws/2);

disp(omegaas, "Pre-warped stop band frequency = ");

N = log10((10^(0.1alphas)-1)/(10^(0.1alphap)-1)) / (2*log10(omegaas/omegaap));

disp(N, "Filter order = ");

N = ceil(N);

disp(N, "Rounded filter order = ");

omegac = omegaap / ((10^(0.1alphap)-1)^(1/(2N)));

disp(omegac, "Cut-off frequency = ");

hs_normalised = analpf(N, 'butt', [0,0], 1);

disp("Normalized Analog LPF Transfer Function");

disp(hs_normalised);

hs = analpf(N, 'butt', [0,0], omegac);

disp("Analog LPF Transfer Function H(s)");

disp(hs);

z = poly(0, 'z');

H2 = horner(hs, (2/T)*((z-1)/(z+1)));

disp("Digital LPF Transfer Function H(z)");

disp(H2);

[HW, fr] = frmag(H2.num, H2.den,512);

clf();

plot(fr, HW);

xlabel("Normalized Digital Frequency"); ylabel("Magnitude"); title("Frequency Response of Butterworth IIR LPF"); xgrid();

# OUTPUT: 
<img width="1600" height="540" alt="image" src="https://github.com/user-attachments/assets/b05cedcd-447e-4308-ac17-1ad7c3c306d5" />


# RESULT: 

Thus, design of Butterworth Low pass IIR filter waveforms were plotted and output was verified.

