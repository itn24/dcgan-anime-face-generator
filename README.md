DCGAN Anime Face Generator
[!Python 3.11+](https://www.python.org/)
[!TensorFlow 2.16+](https://www.tensorflow.org/)
[!License: MIT](LICENSE)
A Deep Convolutional GAN (DCGAN) that generates 64×64 face images from a 100-dimensional noise vector, following Radford et al. (2015).
Note: the images are anime faces, not photographs of real people.
Dataset
63,565 anime face images (64×64, RGB) from Kaggle (/kaggle/input/datasets/hamidabedinlou/gan-project), trained for 30 epochs with batch size 32. Pixels are scaled to [-1, 1] to match the generator's tanh output.
Quick start
Kaggle: open generating-faces-with-dcgan.ipynb, add the dataset, enable GPU, and run all cells — outputs go to outputs/.
Local:
pip install -r requirements.txt
export DATA_DIR=/path/to/gan-project
jupyter notebook generating-faces-with-dcgan.ipynb
About this version
This is a revised, audited edition of the original notebook. The first run suffered severe mode collapse (near-identical blurry faces) and a display bug that caused green/blue fringing. This version fixes the denormalization, deepens the discriminator (64→128→256→512), corrects the training step, and adds per-epoch image grids, checkpoints, and loss logging. Full details: AUDIT.md.
No FID score is claimed — the model was not retrained here, and the per-epoch grids are the real evidence of quality.
References
Radford et al. (2015), Unsupervised Representation Learning with Deep Convolutional GANs, arXiv:1511.06434
Goodfellow et al. (2014), Generative Adversarial Networks, arXiv:1406.2661
