<picture>
  <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/Gal-Fadlon/Gal-Fadlon/main/assets/profile-compact.jpg">
  <img src="https://raw.githubusercontent.com/Gal-Fadlon/Gal-Fadlon/main/assets/profile.jpg" alt="Gal Fadlon — machine learning research in time series and generative modeling" width="100%">
</picture>

I study how to generate time series when observations are sparse or missing. With the Sequential Learning Group, I work on diffusion models that turn sequences into images and learn from the measurements we actually have.

## Selected publications

**Closing the Loop · PSLR** &nbsp; · &nbsp; *NeurIPS 2026*  
Can a generator help fill in the data it learns from? We alternate between sampling plausible completions and updating the generator. Idan Arbiv and I contributed equally. [Project page](https://imageni2r.vercel.app/closing-the-loop)

**ImagenI2R** &nbsp; · &nbsp; *NeurIPS 2025*  
We use a transformer to complete an irregular series, then train an image diffusion model with a mask that distinguishes observed values from estimates. Idan Arbiv and I contributed equally. [Paper](https://arxiv.org/abs/2510.06699) · [Code](https://github.com/azencot-group/ImagenI2R)

**ImagenTime** &nbsp; · &nbsp; *NeurIPS 2024*  
We map time series into images with invertible transforms. A diffusion model learns in image space, and the inverse transform converts its samples back into short or long sequences. [Paper](https://arxiv.org/abs/2410.19538) · [Code](https://github.com/azencot-group/ImagenTime)

**DBSE** &nbsp; · &nbsp; *ICML 2024*  
We learn what stays fixed in a sequence from a single element, then model what changes across the remaining steps. [Paper](https://proceedings.mlr.press/v235/berman24a.html) · [Code](https://github.com/azencot-group/DBSE)

## Selected projects

- **Camera Connect Four** reads a physical board with OpenCV, tracks each turn and calls out the computer’s next move. [See the board and detection pipeline](https://github.com/Gal-Fadlon/camera-connect-four#readme)
- **Open-set recognition** learns an embedding for handwritten digits and tests when a classifier should reject an unfamiliar image. [Explore the experiments](https://github.com/Gal-Fadlon/Open-Set-Recognition-With-Contrastive-Learning#readme)
- **Trigram prediction with Hadoop** turns 218 GB of Google Books counts into ranked next-word candidates through four MapReduce jobs. [Follow a phrase through the pipeline](https://github.com/Gal-Fadlon/hadoop-trigram-prediction#readme)
