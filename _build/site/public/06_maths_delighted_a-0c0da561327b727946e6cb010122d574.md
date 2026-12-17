# A delighted face, and similarity of faces (Maths)

## Exercise 5: Delighted time

:::{admonition} Exercise 5: Delighted time
:class: tip
1. Sketch a delighted face on a 4×4 grid.
2. Write it as 0s and 1s.
:::

:::{admonition} Solution
:class: dropdown
$$
D = \begin{pmatrix}0&1&1&0\\0&0&0&0\\1&1&1&1\\0&1&1&0\end{pmatrix}\qquad \operatorname{vec}(D) = \begin{pmatrix}0\\0\\1\\0\\1\\0\\1\\1\\1\\0\\1\\1\\0\\0\\1\\0\end{pmatrix}
$$
:::

## Comparing images

:::{admonition} Exercise 6.1 and 6.2: Delighted × Sad
:class: tip
Multiply the delighted face by the sad face, square by square, and add up the entries.
:::

:::{admonition} Solution
:class: dropdown
$$
\begin{pmatrix}0&1&1&0\\0&0&0&0\\1&1&1&1\\0&1&1&0\end{pmatrix} \odot \begin{pmatrix}0&1&1&0\\0&0&0&0\\0&1&1&0\\1&0&0&1\end{pmatrix} = \begin{pmatrix}0&1&1&0\\0&0&0&0\\0&1&1&0\\0&0&0&0\end{pmatrix}\qquad \Rightarrow\quad \text{Delighted}\cdot\text{Sad} = 4
$$
:::

:::{admonition} Exercise 6.3: Delighted × Happy
:class: tip
Multiply the delighted face by the happy face, square by square, and add up the entries.
:::

:::{admonition} Solution
:class: dropdown
$$
\begin{pmatrix}0&1&1&0\\0&0&0&0\\1&1&1&1\\0&1&1&0\end{pmatrix} \odot \begin{pmatrix}0&1&1&0\\0&0&0&0\\1&0&0&1\\0&1&1&0\end{pmatrix} = \begin{pmatrix}0&1&1&0\\0&0&0&0\\1&0&0&1\\0&1&1&0\end{pmatrix}\qquad \Rightarrow\quad \text{Delighted}\cdot\text{Happy} = 6
$$
:::

## What emotions look the same

:::{admonition} Exercise 7: Similarity of faces
:class: tip
Compare every face with every other face, including itself, and fill in a table of totals. The table is symmetric, so you only need to work out half of it.
:::

:::{admonition} Solution
:class: dropdown
| | Happy | Delighted | Sad |
|---|:---:|:---:|:---:|
| **Happy** | 6 | 6 | 2 |
| **Delighted** | 6 | 8 | 4 |
| **Sad** | 2 | 4 | 6 |

As a matrix:

$$
\begin{pmatrix} 6 & 6 & 2 \\ 6 & 8 & 4 \\ 2 & 4 & 6 \end{pmatrix}
$$

A large total means two faces look alike. Happy and delighted score 6, while happy and sad score only 2.
:::

