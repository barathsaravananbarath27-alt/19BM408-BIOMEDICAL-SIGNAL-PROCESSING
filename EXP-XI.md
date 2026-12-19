# Power Spectral Analysis of EEG Signal
# AIM :

To perform spectral analysis of an EEG signal using FFT in MATLAB.

# THEORY :

EEG signals contain multiple frequency components that correspond to different brain activities. Spectral analysis is a technique used to identify the distribution of signal power across different frequency components.
The Fast Fourier Transform (FFT) is an efficient algorithm used to compute the Discrete Fourier Transform (DFT). It converts the signal from the time domain into the frequency domain, allowing us to observe the dominant frequencies present in the EEG signal.
The mathematical expression for the Discrete Fourier Transform is:

X(k)=∑_(n=0)^(N-1)▒〖x(n)〗 e^(-j2πkn/N)

where:
x(n)= input signal
X(k)= frequency spectrum
N= number of samples
Using FFT, the computational complexity is reduced from N² operations to N log₂ N operations, making it suitable for real-time biomedical signal analysis.
Spectral analysis helps in identifying EEG rhythms such as alpha and beta waves, which are important in neurological studies, sleep analysis, and brain-computer interface systems.

# ALGORITHM :
1)Load EEG signal data.
2)Define the sampling frequency.
3)Apply FFT to convert the signal to the frequency domain.    
4)Compute magnitude spectrum.
5) Plot the power spectrum.
6) Identify dominant frequency components.

# MATLAB CODE :
<img width="812" height="1280" alt="WhatsApp Image 2026-12-19 at 11 45 20 AM" src="https://github.com/user-attachments/assets/b61e8b91-aa1e-4ec7-9c2a-1c76eb48d5f3" />
<img width="1600" height="679" alt="WhatsApp Image 2026-12-19 at 11 46 13 AM" src="https://github.com/user-attachments/assets/a65aecaa-5b2f-459a-ad25-48212ee008d3" />


# OUTPUT GRAPH :
<img width="1280" height="1172" alt="WhatsApp Image 2026-12-19 at 11 45 43 AM" src="https://github.com/user-attachments/assets/29a9be5c-e1c4-43b0-b0e6-6db0e40eafee" />

# RESULT :
The EEG signal spectrum was successfully obtained using FFT and frequency components were analyzed.

