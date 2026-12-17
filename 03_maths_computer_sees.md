# How a computer sees a face (Maths)

:::{admonition} Exercise 1: Happy time
:class: tip
1. Sketch a happy face by shading squares on a 4×4 grid.
2. Write the same face as 0s and 1s, with 1 for a shaded square and 0 for an empty one.
:::

:::{admonition} Solution
:class: dropdown
One possible answer:

$$
H = \begin{pmatrix}0&1&1&0\\0&0&0&0\\1&0&0&1\\0&1&1&0\end{pmatrix}
$$
:::

## How a computer sees a happy face

A photo is a grid of pixels, and each pixel is a number for its brightness. Laying the grid out column by column turns the image into one long vector. For the 4×4 happy face $H$:

$$
H = \begin{pmatrix}0&1&1&0\\0&0&0&0\\1&0&0&1\\0&1&1&0\end{pmatrix}
\quad\longrightarrow\quad
\operatorname{vec}(H) = \begin{pmatrix}0\\0\\1\\0\\1\\0\\0\\1\\1\\0\\0\\1\\0\\0\\1\\0\end{pmatrix}
$$

## Exercise 2: Happy times happy

To compare two faces, multiply them square by square. This is entry-by-entry multiplication, not matrix multiplication, and it is written $\odot$ here. Then add up the result.

:::{admonition} Exercise 2.1 to 2.3: Happy × Happy
:class: tip
1. Multiply the happy face by itself, square by square.
2. Write the result as a grid.
3. Add up all the entries.
:::

:::{admonition} Solution
:class: dropdown
$$
\begin{pmatrix}0&1&1&0\\0&0&0&0\\1&0&0&1\\0&1&1&0\end{pmatrix} \odot \begin{pmatrix}0&1&1&0\\0&0&0&0\\1&0&0&1\\0&1&1&0\end{pmatrix} = \begin{pmatrix}0&1&1&0\\0&0&0&0\\1&0&0&1\\0&1&1&0\end{pmatrix}\qquad \Rightarrow\quad \text{Happy}\cdot\text{Happy} = 6
$$
:::

Multiplying a face by itself keeps every 1 it already had, so the total counts the 1s in the image. Here that is 6.
