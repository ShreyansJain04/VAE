# Variational autoencoder for an FPGA: model side

The software half of a Digital Systems project that ran a **variational autoencoder for MNIST on a Nexys 4 FPGA**.

| | |
|---|---|
| [`quantVAE.ipynb`](quantVAE.ipynb) | Trains a small VAE (100 → 20 → 2-D latent → 20 → 100) on MNIST downsampled to 10×10, then exports every weight and bias as 16-bit fixed point (Q15) text files for the hardware, and checks a quantized decoder against the float one |
| [`vae_scratch.ipynb`](vae_scratch.ipynb) | The same forward pass written with plain Python lists (no NumPy, no PyTorch) — dot products, ReLU and reparameterized sampling — as a step-by-step reference for the hardware design |
| `finalproject.zip`, `raw.zip` | Project files and exported weights |

The SystemVerilog implementation lives in [DigitalSystemsVAE](https://github.com/ShreyansJain04/DigitalSystemsVAE). Testbench notes: [project page on Notion](https://pranavjoshiiitgn.notion.site/Digital-Systems-Project-dc1164969b4342769945748a24a9ef5e?pvs=4). Write-up: [VAE on FPGA](https://shreyansjain04.github.io/projects/fpga-vae/).

---

<sub>More projects at <a href="https://shreyansjain04.github.io">shreyansjain04.github.io</a>.</sub>
