# HAMMING WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Hamming Window and study its frequency characteristics.
# THEORY:

Hamming window is defined as:

w(n)=0.54-0.46cos⁡(2πn/N)

Characteristics:
Reduced side lobes

Better stopband attenuation (~41 dB)

Slightly wider main lobe than rectangular

Reduced ripple

Design Equation:

h(n)=h_d (n)⋅w(n)

Where hd(n) is ideal impulse response.

# ALGORITHM:
1.	Choose N and ωc
2.	Compute ideal impulse response
3.	Generate Hamming window
4.	Multiply and obtain h(n)
5.	Plot magnitude & phase

# MATLAB CODE :
<img width="778" height="1280" alt="WhatsApp Image 2026-12-19 at 11 35 54 AM" src="https://github.com/user-attachments/assets/0b0636bf-61c9-4150-b5e4-8f933cd766aa" />
<img width="955" height="1280" alt="WhatsApp Image 2026-12-19 at 11 35 54 AM (1)" src="https://github.com/user-attachments/assets/69d9bf25-83a0-4b41-9cba-51f64ec7b6ea" />

# OUTPUT GRAPH :
<img width="1104" height="1280" alt="WhatsApp Image 2026-12-19 at 11 36 08 AM" src="https://github.com/user-attachments/assets/0b900f4a-d04d-4a82-9bcd-4f41ce82ed4c" />

# RESULT :
The FIR filter was designed using Hamming window .

