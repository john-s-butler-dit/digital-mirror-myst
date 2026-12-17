# A sad face, and comparing faces (Maths)

## Exercise 3: Sad time

:::{admonition} Exercise 3: Sad time
:class: tip
1. Sketch a sad face on a 4×4 grid.
2. Write it as 0s and 1s.
:::

:::{admonition} Solution
:class: dropdown
$$
S = \begin{pmatrix}0&1&1&0\\0&0&0&0\\0&1&1&0\\1&0&0&1\end{pmatrix}\qquad \operatorname{vec}(S) = \begin{pmatrix}0\\0\\0\\1\\1\\0\\1\\0\\1\\0\\1\\0\\0\\0\\0\\1\end{pmatrix}
$$
:::

## Exercise 3.1 to 3.3: Sad times sad

:::{admonition} Solution
:class: dropdown
$$
\begin{pmatrix}0&1&1&0\\0&0&0&0\\0&1&1&0\\1&0&0&1\end{pmatrix} \odot \begin{pmatrix}0&1&1&0\\0&0&0&0\\0&1&1&0\\1&0&0&1\end{pmatrix} = \begin{pmatrix}0&1&1&0\\0&0&0&0\\0&1&1&0\\1&0&0&1\end{pmatrix}\qquad \Rightarrow\quad \text{Sad}\cdot\text{Sad} = 6
$$
:::

## Comparing faces

Both faces are now vectors, so comparing them means multiplying matching entries and adding. This is the same as the dot product of the two vectors.

$$
\operatorname{vec}(H)\cdot\operatorname{vec}(S) = 2,
\qquad
\operatorname{vec}(H)\cdot\operatorname{vec}(H) = 6,
\qquad
\operatorname{vec}(S)\cdot\operatorname{vec}(S) = 6
$$

## Exercise 4: Happy and sad times

:::{admonition} Exercise 4.1 to 4.3: Happy × Sad
:class: tip
Multiply the happy face by the sad face, square by square, and add up the entries.
:::

:::{admonition} Solution
:class: dropdown
$$
\begin{pmatrix}0&1&1&0\\0&0&0&0\\1&0&0&1\\0&1&1&0\end{pmatrix} \odot \begin{pmatrix}0&1&1&0\\0&0&0&0\\0&1&1&0\\1&0&0&1\end{pmatrix} = \begin{pmatrix}0&1&1&0\\0&0&0&0\\0&0&0&0\\0&0&0&0\end{pmatrix}\qquad \Rightarrow\quad \text{Happy}\cdot\text{Sad} = 2
$$
:::

## Different images

The same calculation works on the long vectors. Only two positions hold a 1 in both faces, so the total is 2.

$$
\begin{pmatrix}0\\0\\1\\0\\1\\0\\0\\1\\1\\0\\0\\1\\0\\0\\1\\0\end{pmatrix} \odot \begin{pmatrix}0\\0\\0\\1\\1\\0\\1\\0\\1\\0\\1\\0\\0\\0\\0\\1\end{pmatrix} = \begin{pmatrix}0\\0\\0\\0\\1\\0\\0\\0\\1\\0\\0\\0\\0\\0\\0\\0\end{pmatrix}
\qquad\Rightarrow\quad \text{total} = 2
$$
