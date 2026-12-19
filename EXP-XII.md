# ECG Signal Analysis and QRS Detection using MATLAB
# AIM:

To analyze an ECG signal and detect QRS complexes using MATLAB.

# THEORY:

Electrocardiography (ECG) is a diagnostic technique used to measure the electrical activity of the heart. The ECG signal is generated due to the depolarization and repolarization of cardiac muscle cells during each heartbeat.
A typical ECG waveform consists of several components:

•	P wave – atrial depolarization

•	QRS complex – ventricular depolarization

•	T wave – ventricular repolarization

Among these components, the QRS complex has the highest amplitude and is the most significant feature used for detecting heart rate and cardiac abnormalities.
ECG signals are often affected by noise such as:

•	baseline wander

•	muscle noise

•	power-line interference (50 Hz)

Signal processing techniques are used to filter noise and extract useful features from ECG signals. One important technique is QRS detection, which identifies the location of ventricular depolarization peaks.
MATLAB provides functions such as findpeaks() that help detect QRS complexes automatically. Detecting QRS peaks allows biomedical engineers and doctors to calculate heart rate and identify arrhythmias.

# ALGORITHM :
1.	Load ECG signal data.
2.	Define the sampling frequency.
3.	Plot the ECG signal waveform.
4.	Apply a threshold-based method to detect QRS peaks.
5.	Mark the detected peaks on the ECG signal.
6.	Display the result.

# MATLAB CODE :
<img width="1280" height="889" alt="WhatsApp Image 2026-12-19 at 11 49 27 AM" src="https://github.com/user-attachments/assets/064ec438-6459-46ce-b421-bbb3e0f07149" />
<img width="1140" height="1280" alt="WhatsApp Image 2026-12-19 at 11 49 27 AM (1)" src="https://github.com/user-attachments/assets/74652398-b048-432d-bc9c-018b2e8c9649" />

# OUTPUT GRAPH :
<img width="980" height="1280" alt="WhatsApp Image 2026-12-19 at 11 49 27 AM (2)" src="https://github.com/user-attachments/assets/8251e69b-19a3-4f81-b102-e379a006f5ba" />

# RESULT :
The ECG signal was analyzed and QRS complexes were successfully detected using MATLAB.

