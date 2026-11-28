# Audio Augmentation: Before and After

A small, reproducible listening example inspired by [Audiomentations](https://github.com/iver56/audiomentations). It demonstrates the effect of adding Gaussian noise to an audio signal.

> **Note:** This is a sample README section, **not** an official Audiomentations example or a pull request. The audio below is synthetic speech generated for this demo, with Gaussian noise added to the augmented version.

## Listen and compare

| Original audio | Augmented audio — Gaussian noise |
| :--- | :--- |
| ![Waveform of the original audio](assets/original_waveform.png) | ![Waveform after adding Gaussian noise](assets/augmented_waveform.png) |
| 🎧 **[Listen to original WAV](assets/original.wav)** | 🎧 **[Listen to augmented WAV](assets/augmented.wav)** |
| ▶ **[Play original MP4](assets/original_with_waveform.mp4)** | ▶ **[Play augmented MP4](assets/augmented_with_waveform.mp4)** |

**What to notice:** The augmented recording contains a soft hiss from Gaussian noise, including in the quiet intervals. The overall speech content and timing remain unchanged. Both clips use a mono, 16 kHz signal and have the same duration (approximately 6.84 seconds).

### Why offer both WAV and MP4?

- **WAV** preserves the uncompressed audio and can be used in experiments. A Markdown link opens the file, but GitHub's README does **not** display an inline `<audio>` player.
- **MP4** packages the same audio with a static waveform image. You can open the video file to listen while viewing the waveform. To embed a video *inside* a GitHub README, upload it through GitHub's supported video-attachment workflow and use the resulting asset URL on its own line; linking a committed MP4 file does not itself create an inline video player.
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
