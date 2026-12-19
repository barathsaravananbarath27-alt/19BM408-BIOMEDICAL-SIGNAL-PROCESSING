# HANNING WINDOW BASED FIR FILTER DESIGN

# AIM:

To design a Low Pass FIR filter using Hanning (Hann) Window and analyze its response.
# THEORY :

Hanning window is defined as:

w(n)=0.5-0.5cos⁡(2πn/N)

Characteristics:

1)Smooth tapering at ends

2)Reduced spectral leakage

3)Moderate stopband attenuation (~31 dB)

4)Wider main lobe than Hamming

Design Equation:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Select N and ωc
2.	Compute ideal response
3.	Generate Hanning window
4.	Multiply and obtain FIR coefficients
5.	Plot response

# MATLAB CODE :
<img width="1137" height="1280" alt="WhatsApp Image 2026-12-19 at 11 40 11 AM" src="https://github.com/user-attachments/assets/1b5b3f80-b3a9-4749-9436-4b3707224f13" />
<img width="989" height="1280" alt="WhatsApp Image 2026-12-19 at 11 39 24 AM" src="https://github.com/user-attachments/assets/fd99e366-ce3a-44af-9fe9-b4878297a204" />

# OUTPUT GRAPH :
<img width="1083" height="1280" alt="WhatsApp Image 2026-12-19 at 11 39 44 AM" src="https://github.com/user-attachments/assets/7bae6c2c-ff64-444e-a5a2-b06f7d260f98" />

# RESULT :
The FIR filter was designed using Hanning window.
