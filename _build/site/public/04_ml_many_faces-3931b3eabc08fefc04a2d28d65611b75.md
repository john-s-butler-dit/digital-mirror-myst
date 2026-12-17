# We need loads of faces (Machine Learning)

## I would like to thank the Academy

:::{figure} images/academy-award.png
:alt: A golden Academy Award statuette.
:width: 25%

Thanking the Academy.
:::

A single frame from the webcam is $640\times 480 = 307\,200$ pixels. Filming for 15 seconds gave **450 faces**, one per frame.

## We need loads of faces

Each face becomes a column of 307 200 numbers. Stacking all 450 faces side by side gives a big matrix:

$$
\underbrace{\begin{pmatrix} \vert & & \vert \\ \mathbf{f}_1 & \cdots & \mathbf{f}_{450} \\ \vert & & \vert \end{pmatrix}}_{307\,200 \times 450}
$$

## Average looking

Averaging all the frames gives the **mean face**.

:::{figure} images/pipeline-overview.png
:alt: Diagram: input frames labelled Happy, Angry, Weirded out, Sick, Sad and Happy again feed into a mean face, then a grid of eigenfaces, and an original frame becomes the Digital Mirror image.

The Digital Mirror pipeline: input frames, mean face, eigenfaces ("ownfaces"), and the final Digital Mirror image.
:::

