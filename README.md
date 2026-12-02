# Audio Augmentation: Before and After

A small, reproducible listening example inspired by [Audiomentations](https://github.com/iver56/audiomentations). It demonstrates the effect of adding Gaussian noise to an audio signal.

> **Note:** This is a sample README section, **not** an official Audiomentations example or a pull request. The audio below is synthetic speech generated for this demo, with Gaussian noise added to the augmented version.

## Table of contents

- [Listen and compare](#listen-and-compare)
  - [Original audio](#original-audio)
  - [Augmented audio — Gaussian noise](#augmented-audio--gaussian-noise)
  - [Why offer both WAV and MP4?](#why-offer-both-wav-and-mp4)
- [Reproduce a similar augmentation](#reproduce-a-similar-augmentation)
- [Repository layout](#repository-layout)
- [References](#references)

## Listen and compare

| Original audio | Augmented audio — Gaussian noise |
| :--- | :--- |
| ![Waveform of the original audio](assets/original_waveform.png) | ![Waveform after adding Gaussian noise](assets/augmented_waveform.png) |
| 🎧 **[Listen to original WAV](assets/original.wav)** | 🎧 **[Listen to augmented WAV](assets/augmented.wav)** |

### Original audio

https://github.com/user-attachments/assets/b2d9e1d0-a426-48db-9f66-2b32f2cd1c4b

### Augmented audio — Gaussian noise

https://github.com/user-attachments/assets/0db3ed69-9442-4d6f-b81c-e52f52d0877e

Press **Play**, then enable sound with the speaker control. The blue playhead sweeps across the waveform in sync with the audio; the shaded area marks the elapsed portion. The cursor and timer follow the video when you pause or seek.

**What to notice:** The augmented recording contains a soft hiss from Gaussian noise, including in the quiet intervals. The overall speech content and timing remain unchanged. Both clips use a mono, 16 kHz signal and have the same duration (approximately 6.84 seconds).

### Why offer both WAV and MP4?

- **WAV** preserves the uncompressed audio and can be used in experiments. A Markdown link opens the file, but GitHub's README does **not** display an inline `<audio>` player.
- **MP4** packages the audio with an animated waveform playhead and elapsed-time display. The videos above are uploaded as GitHub attachments so you can play them directly in this README. Copies are also available in `assets/` for local playback.
- **PNG** waveform images display inline in a GitHub README using normal Markdown image syntax.

For a page with actual **Play / Pause controls next to each waveform**, use [preview.html](preview.html) as a local webpage or publish it using GitHub Pages. GitHub's repository view of an HTML file is not the same as hosting it on GitHub Pages.

## Reproduce a similar augmentation

Install the required packages:

```bash
pip install audiomentations soundfile
```

Run this Python snippet from the folder containing this README:

```python
import soundfile as sf
from audiomentations import AddGaussianNoise

# The provided audio is mono, float32, sampled at 16 kHz.
samples, sample_rate = sf.read("assets/original.wav", dtype="float32")

transform = AddGaussianNoise(
    min_amplitude=0.009,
    max_amplitude=0.011,
    p=1.0,
)

augmented_samples = transform(samples=samples, sample_rate=sample_rate)
sf.write("assets/my_augmented.wav", augmented_samples, sample_rate)
```

`AddGaussianNoise` draws random noise, so a newly generated clip will sound similar but will not be byte-for-byte identical to the bundled demo. The bundled audio and waveform were generated for illustration with a fixed Gaussian noise amplitude of 0.010.

## Repository layout

```text
README.md
preview.html
assets/
  original.wav
  augmented.wav
  original_waveform.png
  augmented_waveform.png
  original_with_waveform.mp4
  augmented_with_waveform.mp4
```

### References

- [Audiomentations repository](https://github.com/iver56/audiomentations)
- [AddGaussianNoise documentation](https://iver56.github.io/audiomentations/waveform_transforms/add_gaussian_noise/)
