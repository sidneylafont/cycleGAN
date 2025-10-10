# CycleGAN Monet Image-to-Image Translation

Implementation of CycleGAN model that translates images from one domain to another (i.e. transforms regular picture to look like a Monet painting). 

This project was written in a research paper style, to read the full paper please view: CycleGAN_Monet_research_paper.pdf

# Abstract

Image-to-Image translation is a computer vision problem that attempts to translate an image into a specific domain style by learning a function F(X) → Y, where X and Y represent different domain styles. This could result in major alterations, such as transforming an image to appear like it was taken in the winter, or smaller changes, such as transforming horses in an image to look like zebras. This has widespread applications to help change the appearance of videos or images, but it has some major challenges. The biggest challenge is that paired images that are identical apart from the domain style rarely exist. In many cases, it would be impossible to curate such a dataset, hence the need for research into this problem. To create the most effective Image-to-Image translation possible my program learns another function, G(Y) → X, which learns the reverse translation of F such that G(F(X)) → X, and allows both F and G to learn cyclically off of each others’ results. This technique has been shown to be highly effective compared to earlier methods and in this paper, I will demonstrate its application to translating regular photos into Monet paintings’ domain style.

# Files

* CycleGAN_Monet_research_paper.pdf: Final research paper summarizing my project, related work, methodology/implementation, experiments/results, and references
* cycleGAN.ipynb: Implementation of CycleGAN in Python using TensorFlow, training, and testing  

# Architecture

The complete model includes two Generators, F(X) → Y and G(Y) → X, which convert regular photos to the Monet painting domain style, X, and Monet paintings to regular photo domain style, Y. It also includes two discriminators, DX(x) and DY (y), which determine how indistinguishable an image is from the Monet painting or photo domain style. Both F(X) and G(Y) are trained at the same time through the cyclic training process which is described in fig. 6, which is based on the model from

For specific Generator and Discriminator Architecturs refer to figures 4 & 5 in the research paper