### 1. Short-Time Fourier Transform (STFT)

The STFT of a signal \( x(t) \) with analysis window \( g(t) \) is defined as:

$$
X(t, f) = \int_{-\infty}^{\infty} x(\tau)\, g(\tau - t)\, e^{-j 2 \pi f \tau} \, d\tau
$$

This assumes the frequency content is locally stationary within each window.

---

### 2. Chirplet Transform (CT)

The Chirplet Transform generalizes the STFT by introducing a **quadratic phase modulation** with chirp rate \( \alpha \):

$$
C_x(t, f, \alpha) = \int_{-\infty}^{\infty} x(\tau)\, g(\tau - t)\,
e^{-j \pi \alpha (\tau - t)^2}\,
e^{-j 2 \pi f \tau} \, d\tau
$$

- $\alpha$ : chirp modulation rate (Hz/s)  
- $g(t)$ : Gaussian analysis window  

When $\alpha = 0$, the Chirplet Transform reduces to the STFT.

---

### 3. Gaussian Window

In this implementation, the Gaussian window is:

$$
g(t) = \exp \left( -6 \left( \frac{t}{T_w} \right)^2 \right)
$$

where \( T_w \) is the effective half-width of the window.

---

### 4. Operators Used in Implementation

Two operators are applied in the algorithm before windowing:

- **Rotation Operator (frequency shear):**

$$
R(\tau) = \exp \big( -j \pi \alpha \, \tau^2 \big)
$$

- **Shift Operator (frequency shift):**

$$
S(t,\tau) = \exp \big( j 2 \pi \alpha \, t \tau \big)
$$

---

### 🔎 Interpretation

- If the signal has a **chirp-like structure**, choosing \( \alpha \) close to the actual chirp rate produces a sharper time–frequency representation.  
- If \( \alpha = 0 \), the result is equivalent to the **STFT**.  
