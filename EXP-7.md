# RECTANGULAR WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Rectangular Window and analyze its magnitude and phase response using MATLAB.
# Theory :
Rectangular Window
The Rectangular window is defined as:
        w(n)=1≤n≤N
Characteristics:
Narrowest main lobe

Highest side lobes

High ripple (Gibbs phenomenon)

Sharp transition width

It simply truncates the ideal impulse response.

Design Equations
Ideal Low Pass Impulse Response:

h_d (n)=(sin⁡ω_c (n-α))/(π(n-α))

Where:

α=N/2

Actual filter:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Choose filter order N
2.	Choose cutoff frequency ωc
3.	Generate ideal impulse response
4.	Generate rectangular window
5.	Multiply both
6.	Plot frequency response

# MATLAB CODE :
<img width="1279" height="1155" alt="WhatsApp Image 2026-12-19 at 11 11 09 AM" src="https://github.com/user-attachments/assets/3afe1aad-7576-45e0-9e80-2ad6ffa67941" />
<img width="911" height="1280" alt="WhatsApp Image 2026-12-19 at 11 11 09 AM (1)" src="https://github.com/user-attachments/assets/d5f5e980-2a87-40d1-97d5-be0f60bc05a6" />

# OUTPUT GRAPH :
<img width="960" height="1280" alt="WhatsApp Image 2026-12-19 at 11 11 09 AM (2)" src="https://github.com/user-attachments/assets/0e818795-523c-46db-b404-db5410fc8ea3" />

# RESULT :
The FIR filter was designed using Rectangular window.
