Window functions
- Redistribute spectral leakage
- But is that important? Blackman and blackmanharris "looks" different, but one suppresses -60dB and the other suppresses -100dB - -60dB is not exactly 0 but it's really close. They effectively do the same thing... Whereas (Exponential, 2.5, 1) really looks completely different.
- We focus on the main lobe. e.g. Flattop and Blackmanharris **are** different because flattop is wider.
- Different windows have their applications.
- **Good idea**: Listen for the differences between two signals that are windowed differently!

Wavelet
- Why use wavelet over STFT? Because it retains the resolution for all frequencies, by scaling the window function.
- "Wavelet is a special case of STFT" - not entirely wrong but not entirely correct too...

How does STFT fit in ADRess?
- First we need to take the STFT of a stereo recording, then we perform another analysis (ADRess) based on each bin.
- *It also uses phase difference between the two channels. So if the sources have the same phase differences then we won't be able to separate them* (I don't think my description on this is correct. It's the intensity difference, not the phase difference. The phase difference, or the time delay / [attenuation?], is used in Leddy's paper.)

How does wavelet fit in ADRess?
- Not very interesting - Replace STFT with wavelet and see the difference 

Phase
- What is a phase?

  When we have a sine wave, we can add some value to shift it to the left/right. This is the phase.
- Fourier analysis also extracts Phase difference. It is captured in the STFT spectrogram. If we wish to get the original signal back from STFT, we would need this phase difference.
- **Could be important in ADRess, but I don't know yet.**

