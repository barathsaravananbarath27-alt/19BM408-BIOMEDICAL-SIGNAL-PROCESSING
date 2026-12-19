# COMPUTATION OF DISCRETE FOURIER TRANSFORM (DFT) OF A DISCRETE-TIME SIGNAL
#  Aim :
To compute and plot the Discrete Fourier Transform (DFT) of a given discrete-time signal using MATLAB.
# Apparatus / Software Required:
•	Computer / Laptop

•	MATLAB software
# Theory :
A discrete-time signal may contain multiple frequency components.
The Discrete Fourier Transform (DFT) converts a signal from the time domain into the frequency domain and shows the strength of each frequency present in the signal.
MATLAB computes DFT efficiently using the Fast Fourier Transform (FFT) algorithm.

Mathematical Expression:
X(k)=∑_(n=0)^(N-1)▒〖x(n)" " 〗 e^(-j2πkn/N)

Where:
	x(n)→ input signal.
  X(k)→ frequency spectrum.
  N→ number of samples.

# Algorithm :
	1) Start the program
	2) Define the discrete-time signal x(n)
	3) Find the length of the signal
	4) Compute the DFT using fft()
	5) Calculate magnitude spectrum using abs()
	6) Plot the DFT using stem()
	7)Stop the program

# MATLAB CODE :
<img width="2258" height="3000" alt="WhatsApp Image 2026-12-19 at 10 41 03 AM" src="https://github.com/user-attachments/assets/7882e353-2f3f-49c1-9cff-e0175dedfecf" />
<img width="2230" height="1778" alt="WhatsApp Image 2026-12-19 at 10 41 46 AM" src="https://github.com/user-attachments/assets/5c28221d-c9a3-4abd-a51c-cc27f047fe05" />

# OUTPUT GRAPH :
<img width="2040" height="3854" alt="WhatsApp Image 2026-12-19 at 10 41 46 AM (1)" src="https://github.com/user-attachments/assets/096f9f4f-4dec-43ec-9eef-6257b62ee5fa" />

# Result :
Thus, the Discrete Fourier Transform of the given discrete-time signal was successfully computed and plotted using MATLAB.



