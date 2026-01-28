Learning Probability Density Functions Using Data Only
Overview

This project focuses on learning the probability density function (PDF) of an unknown random variable using only data samples, without assuming any analytical or parametric form.

A nonlinear transformation is applied to NO₂ concentration data, and a Generative Adversarial Network (GAN) is trained to implicitly learn the distribution of the transformed variable. The final PDF is approximated numerically using Kernel Density Estimation (KDE) over GAN-generated samples.

Dataset

Dataset: India Air Quality Dataset

Feature Used: NO₂ concentration

Preprocessing Steps:

Missing values removed

Nonlinear transformation applied

Data standardized to zero mean and unit variance for stable GAN training

Methodology
1. Data Transformation

The original NO₂ values 𝑥 are transformed into a new variable 
𝑧 using the following nonlinear transformation:

𝑧=𝑥+𝑎_rsin(𝑏_r𝑥)

The transformation parameters obtained from code execution are:

𝑎_𝑟=3.0
𝑏_𝑟=1.2

This transformation increases the complexity of the distribution and ensures that no standard parametric probability density function can be assumed.

2. GAN Architecture
Generator

Input: Random noise sampled from N(0,1)

Architecture:

1 → 128 → 256 → 128 → 1

Activation: ReLU

Discriminator

Input: Real and generated samples of𝑧

Architecture:

1 → 128 → 256 → 128 → 1

Activation: LeakyReLU (negative slope = 0.2)

Output activation: Sigmoid

3. Noise Reduction and Training Strategy

To reduce noise and stabilize training:

The transformed data was standardized

The discriminator learning rate was kept lower than the generator

Discriminator capacity was controlled to prevent overfitting

These steps ensured smooth gradients and stable adversarial training.

4. Training Process

Optimizer: Adam

Loss Function: Binary Cross Entropy

Training was performed until the discriminator and generator losses became stable

The loss curves show bounded oscillatory behavior, which is characteristic of stable GAN training.

Results and Graph Interpretation
Original NO₂ Distribution

The histogram of raw NO₂ values shows a highly right-skewed distribution with a long tail.

Transformed Data Distribution

After nonlinear transformation, the data exhibits increased complexity and deviation from simple parametric forms.

Generated Data Distribution

The GAN-generated samples closely resemble the transformed data distribution, indicating successful learning.

PDF Comparison

The KDE plots of real transformed data and generated data show close overlap, confirming that the GAN has learned the underlying probability density.

Loss Curves

The discriminator and generator loss curves remain bounded and stable throughout training, indicating no mode collapse or divergence.

Q–Q Plot

The Q–Q plot shows strong alignment between real and generated distributions, with minor deviations in the tails.

Quantitative Evaluation
Metric	Value
Mode Coverage	Good
Quality of Generated Distribution	Moderate
KS Statistic	0.24154
Wasserstein Distance	0.45188
Observations
Mode Coverage

The generator successfully captures the dominant modes of the transformed data distribution, indicating effective mode coverage.

Training Stability

Stable loss curves confirm that discriminator noise was effectively controlled during training.

Quality of Generated Distribution

The generated distribution closely matches the real data, with moderate deviations reflected by the KS statistic.

Conclusion

This project demonstrates that a Generative Adversarial Network can learn an unknown probability density function using data alone, without assuming any analytical form. By stabilizing the discriminator and using KDE over generated samples, a reliable numerical approximation of the PDF was obtained.
