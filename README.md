# Pistachio-Image-Generation
This project explores Generative Adversarial Networks (GANs) to synthesize realistic images of pistachio nuts.

### Objective
The main objective of this project is to synthesize visually realistic pistachio nut images that closely resemble real samples, even under limited training data.
By comparing three adversarial learning approaches, this study aims to:
- Understand how loss functions (Binary Cross-Entropy, Least Squares, and Wasserstein Distance) influence training dynamics.
- Evaluate which GAN variant produces the most realistic and diverse synthetic images.
- Quantify generation quality using Fréchet Inception Distance (FID) as the main evaluation metric.

### Key Steps in the Notebook
- Data Preparation: Loading and normalizing pistachio images to a fixed resolution suitable for GAN training.
- Model 1 – Vanilla GAN:
A baseline model using the standard binary cross-entropy loss for generator–discriminator training.

- Model 2 – LSGAN (Least Squares GAN):
Modifies the discriminator loss to use least squares error instead of binary cross-entropy. This helps stabilize gradients and encourages the generator to produce samples closer to the real data distribution in a continuous manner.

- Model 3 – Wasserstein GAN (WGAN):
Replaces the traditional GAN loss with the Wasserstein distance (Earth Mover’s Distance) to measure how far the generated data distribution is from the real one.
WGAN uses weight clipping (or gradient penalty in later variants) to enforce the Lipschitz constraint, leading to smoother convergence and more stable training.

### GAN Variants
- Vanilla GAN:
Uses a sigmoid output and binary cross-entropy loss. However, it often suffers from vanishing gradients and mode collapse, making it difficult for the generator to learn once the discriminator becomes too strong.

- LSGAN (Least Squares GAN):
Replaces the binary loss with mean squared error (MSE) between the discriminator’s predictions and target labels (1 for real, 0 for fake).
This reduces the gradient saturation problem and provides a stronger learning signal even when the discriminator performs well.
As a result, training is more stable and the generated images tend to have smoother textures.

- WGAN (Wasserstein GAN):
Introduces the Earth Mover’s Distance (Wasserstein-1 metric) to better measure the divergence between the real and generated distributions.
Instead of outputting probabilities, the discriminator (called a “critic” in WGAN) outputs real-valued scores, allowing gradients to remain meaningful throughout training. This leads to more stable training and improved diversity in generated samples.

### Evaluation Metrics
Several metrics were used to assess generation quality:
- Generator Loss: Measures how effectively the generator can fool the discriminator or minimize the Wasserstein distance.
- Discriminator (or Critic) Loss: Indicates how well the model distinguishes between real and fake samples.
- FID (Fréchet Inception Distance):
Quantifies the distance between feature distributions of real and generated images. Lower FID indicates better quality and realism.
Visual Inspection: Qualitative evaluation by observing texture realism, color consistency, and shape similarity to real pistachios.

### Result and Analysis
- Vanilla GAN:
The baseline GAN struggled with convergence. Generated images were blurry and lacked structural detail. Training instability was observed after several epochs, suggesting mode collapse and poor gradient propagation. The Vanilla GAN suffered from unstable training. Images lacked sharpness and diversity, and mode collapse occurred after several epochs. The FID score was 294, reflecting poor distribution alignment.

- LSGAN:
Training was noticeably more stable compared to the vanilla GAN. The generated pistachios appeared smoother, with more realistic shading and fewer artifacts. The least squares loss allowed for continuous feedback even when the discriminator was strong. However, fine details and high-frequency textures were still imperfect. The FID score decreased to 194.

- Wasserstein GAN (WGAN):
Produced the best results overall. The generated pistachio images were sharper, more consistent in structure, and displayed improved texture variety. The Wasserstein distance enabled gradual and meaningful updates to both generator and critic, preventing mode collapse and ensuring stable convergence. The Wasserstein GAN (WGAN) achieved the best overall results, producing clearer, more realistic pistachio shapes and textures with minimal training oscillation. The FID score reached 160, demonstrating strong alignment between real and generated image distributions.

Among the three models, WGAN achieved the lowest FID score, confirming its superior visual fidelity and distribution alignment.

### Why WGAN Performed Best
- The Wasserstein loss provides a smoother, continuous gradient signal, unlike the binary classification loss in standard GANs.
- The critic network evaluates realness based on distance rather than discrete probabilities, leading to more informative training feedback.
- Lipschitz continuity (enforced by weight clipping) stabilizes learning dynamics, reducing oscillations common in vanilla GANs.
  
As a result, WGAN learns a more accurate representation of the real pistachio distribution and generates high-quality, diverse samples.

