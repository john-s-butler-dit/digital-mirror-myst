# What looks the same, and eigenfaces (Machine Learning)

## What looks the same

Doing Exercise 7 for all 450 frames gives a $450\times 450$ similarity matrix. Each square records how alike two frames are, and the frames come from nine expressions: Happy, Angry, Confused, Puppy Dog, Weirded Out, Delighted, Sick, Shocked and Sad.

:::{figure} images/similarity-matrix-450.png
:alt: A 450 by 450 heatmap titled Covariance Matrix of Pixel Intensities, labelled with the nine expressions, with blue blocks along the diagonal.

The 450×450 similarity matrix. The blocks along the diagonal are frames of the same expression.
:::

The slide's tag line for this matrix is "essence bit of the thing".

## Eigenface (ownface)

The directions of greatest variation in this matrix are the **eigenfaces**. Cian calls them *ownfaces*.

:::{figure} images/eigenfaces-grid.png
:alt: A grid of the first 24 ownfaces, grey ghostly images of a face.

The first 24 ownfaces.
:::

## True you

:::{figure} images/ownface-1-and-29.png
:alt: Two ownfaces side by side, Ownface 1 and Ownface 29.

Ownface 1 and Ownface 29. The first holds the broad outline of the face, and later ones add finer detail.
:::

## Your essence

The chart shows how much information each eigenface carries. A handful of eigenfaces carry most of it, and the rest add very little. Below it, faces rebuilt from different ranges of eigenfaces (PC means principal component).

:::{figure} images/eigenface-information.png
:alt: Chart titled Information of each Eigenface, dropping steeply over the first few eigenfaces and then flattening. Dashed lines mark 10%, 5% and 1%.

Information explained by each eigenface.
:::

:::{list-table}
:header-rows: 0

* - ```{image} images/recon-pc-0-10.png
    :alt: Reconstructed frame from PC 0 to 10.
    :width: 100%
    ```
  - ```{image} images/recon-pc-20-30.png
    :alt: Reconstructed frame from PC 20 to 30.
    :width: 100%
    ```
  - ```{image} images/recon-pc-50-100.png
    :alt: Reconstructed frame from PC 50 to 100.
    :width: 100%
    ```
  - ```{image} images/recon-pc-100-200.png
    :alt: Reconstructed frame from PC 100 to 200.
    :width: 100%
    ```
* - PC 0-10
  - PC 20-30
  - PC 50-100
  - PC 100-200
:::

## Add them all together

Adding the contributions together rebuilds the original frame.

:::{figure} images/recon-pc-0-200.png
:alt: A sharp reconstructed frame of a man sitting in a room.
:width: 60%

Reconstructed frame using PC 0-200.
:::

:::{figure} images/eigenface-cumulative.png
:alt: Chart titled Information of the Eigenfaces added together. A curve rises steeply and levels off close to 100 percent.

Cumulative information of the eigenfaces added together. The curve climbs steeply and levels off, so a small number of eigenfaces recovers most of the face.
:::

