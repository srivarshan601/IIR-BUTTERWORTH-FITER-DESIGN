# EXPERIMENT 3: IIR BUTTERWORTH FILTER DESIGN

## AIM

To design IIR Butterworth Low Pass Filter (LPF), High Pass Filter (HPF) and Band Pass Filter (BPF) using SCILAB and analyze their frequency responses.

## APPARATUS REQUIRED

- Personal Computer (PC)
- SCILAB software

## THEORY

An IIR (Infinite Impulse Response) filter is a digital filter in which the present output depends on present and past input samples as well as past output samples.

A Butterworth filter is a type of IIR filter that has a maximally flat frequency response in the passband without any ripples.

The magnitude response of a Butterworth filter is given by:

\[
|H(j\omega)|^2 = \frac{1}{1+(\omega/\omega_c)^{2N}}
\]

Where:

- N = Filter order
- ω = Input angular frequency
- ωc = Cutoff angular frequency

### 1. Low Pass Filter (LPF)

A Low Pass Filter allows frequencies below the cutoff frequency to pass through and attenuates frequencies above the cutoff frequency.

### 2. High Pass Filter (HPF)

A High Pass Filter allows frequencies above the cutoff frequency to pass through and attenuates frequencies below the cutoff frequency.

### 3. Band Pass Filter (BPF)

A Band Pass Filter allows frequencies within a specified frequency range to pass through and attenuates frequencies below and above that range.

## COMMON INPUT SPECIFICATIONS

- Filter type: Butterworth
- Filter order: 4
- Sampling frequency: 8000 Hz
- Cutoff frequency for LPF and HPF: 1000 Hz
- Lower cutoff frequency for BPF: 1000 Hz
- Upper cutoff frequency for BPF: 2500 Hz

---

## PROGRAM (LPF)

```scilab
clc;
clear;
close;

// Filter specifications
N = 4;
fc = 1000;
fs = 8000;

// Normalized cutoff frequency
Wn = fc/(fs/2);

// Design Butterworth Low Pass Filter
[b,a] = iir(N,"lp","butt",Wn,[]);

// Frequency response
[H,f] = frmag(b,a,512);

// Plot frequency response
scf(1);
plot(f,20*log10(abs(H)+1e-10));
xtitle("IIR Butterworth Low Pass Filter","Normalized Frequency","Magnitude (dB)");
xgrid();

// Display coefficients
disp("LPF Numerator Coefficients:");
disp(b);

disp("LPF Denominator Coefficients:");
disp(a);
```

## PROGRAM (HPF)

```scilab
clc;
clear;
close;

// Filter specifications
N = 4;
fc = 1000;
fs = 8000;

// Normalized cutoff frequency
Wn = fc/(fs/2);

// Design Butterworth High Pass Filter
[b,a] = iir(N,"hp","butt",Wn,[]);

// Frequency response
[H,f] = frmag(b,a,512);

// Plot frequency response
scf(2);
plot(f,20*log10(abs(H)+1e-10));
xtitle("IIR Butterworth High Pass Filter","Normalized Frequency","Magnitude (dB)");
xgrid();

// Display coefficients
disp("HPF Numerator Coefficients:");
disp(b);

disp("HPF Denominator Coefficients:");
disp(a);
```

## PROGRAM (BPF)

```scilab
clc;
clear;
close;

// Filter specifications
N = 4;
f1 = 1000;
f2 = 2500;
fs = 8000;

// Normalized cutoff frequencies
Wn = [f1 f2]/(fs/2);

// Design Butterworth Band Pass Filter
[b,a] = iir(N,"bp","butt",Wn,[]);

// Frequency response
[H,f] = frmag(b,a,512);

// Plot frequency response
scf(3);
plot(f,20*log10(abs(H)+1e-10));
xtitle("IIR Butterworth Band Pass Filter","Normalized Frequency","Magnitude (dB)");
xgrid();

// Display coefficients
disp("BPF Numerator Coefficients:");
disp(b);

disp("BPF Denominator Coefficients:");
disp(a);
```

---

## OUTPUT (LPF):

The frequency response graph shows that low-frequency components pass through the filter, while high-frequency components are attenuated.

<img width="1426" height="797" alt="image" src="https://github.com/user-attachments/assets/b8d4f08a-c446-4008-8898-ee4a46c14bb1" />

## OUTPUT (HPF):

The frequency response graph shows that high-frequency components pass through the filter, while low-frequency components are attenuated.

<img width="1535" height="792" alt="image" src="https://github.com/user-attachments/assets/e0103d34-82ee-43af-a3e7-58177b3c09d5" />

## OUTPUT (BPF):

The frequency response graph shows that frequencies between 100 Hz and 300 Hz pass through the filter, while frequencies outside this range are attenuated.
<img width="1530" height="838" alt="image" src="https://github.com/user-attachments/assets/9053497d-3f98-4fad-87ee-803bd78380b6" />

## OUTPUT (BSF):

The frequency response graph shows that frequencies between 100 Hz and 300 Hz are attenuated, while frequencies outside this range pass through the filter.
<img width="1535" height="803" alt="image" src="https://github.com/user-attachments/assets/1843d6da-a9f0-488b-8ea4-eeafeb61eacd" />

---

## RESULT:

Thus, the IIR Butterworth Low Pass Filter (LPF), High Pass Filter (HPF), Band Pass Filter (BPF), and Band Stop Filter (BSF) were designed successfully using SCILAB, and their frequency response characteristics were obtained.
