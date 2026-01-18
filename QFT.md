
**Definitions:**
*   $$N = 2^n$$ (Total states).
*   $$x$$ is the input integer.
*   $$y$$ is the output summation index (an integer from $0$ to $N-1$).
*   $$y$$ represented in binary bits: $$y = y_1 2^{n-1} + y_2 2^{n-2} + \dots + y_n 2^0$$.
*   Therefore, the fraction $$\frac{y}{N} = \sum_{k=1}^n \frac{y_k}{2^k}$$.

---

### The Derivation

$$
\text{QFT}|x\rangle = \frac{1}{\sqrt{N}} \sum_{y=0}^{N-1} e^{2\pi i \frac{x \cdot y}{N}} |y\rangle
$$

(Expand $$y$$ into bits inside the Ket and the Exponent)

$$
= \frac{1}{\sqrt{N}} \sum_{y_1 \in \{0,1\}} \dots \sum_{y_n \in \{0,1\}} e^{2\pi i x \left( \frac{y_1}{2^1} + \frac{y_2}{2^2} + \dots + \frac{y_n}{2^n} \right)} |y_1 y_2 \dots y_n\rangle
$$

(Use property $$e^{A+B} = e^A e^B$$ to turn sum in exponent to product)

$$
= \frac{1}{\sqrt{N}} \sum_{y_1 \dots y_n} \left( \prod_{k=1}^n e^{2\pi i x \frac{y_k}{2^k}} \right) \left( |y_1\rangle \otimes |y_2\rangle \otimes \dots \otimes |y_n\rangle \right)
$$

(Rearrange: Group the sum over $$y_k$$ with the term for $$y_k$$ and the ket $$|y_k\rangle$$. Factorize the tensor product.)

$$
= \frac{1}{\sqrt{N}} \bigotimes_{k=1}^n \left( \sum_{y_k \in \{0,1\}} e^{2\pi i x \frac{y_k}{2^k}} |y_k\rangle \right)
$$

(Evaluate the sum for each qubit. $$y_k$$ is either 0 or 1. If 0, term is $$|0\rangle$$. If 1, term is $$e^{...}|1\rangle$$)

$$
= \frac{1}{\sqrt{N}} \bigotimes_{k=1}^n \left( |0\rangle + e^{2\pi i \frac{x}{2^k}} |1\rangle \right)
$$

(Distribute the normalization factor. $$\sqrt{N} = \sqrt{2^n} = (\sqrt{2})^n$$. Give one $$\frac{1}{\sqrt{2}}$$ to each qubit)

$$
= \bigotimes_{k=1}^n \frac{1}{\sqrt{2}} \left( |0\rangle + e^{2\pi i \frac{x}{2^k}} |1\rangle \right)
$$


$$
= \bigotimes_{k=1}^n \frac{1}{\sqrt{2}} \left( |0\rangle + e^{2\pi i (0.x_k x_{k+1} \dots x_n)} |1\rangle \right)
$$

(Expand the binary fraction in the exponent into a sum, then split into a product of exponentials)

$$
= \bigotimes_{k=1}^n \frac{1}{\sqrt{2}} \left( |0\rangle + \left[ e^{2\pi i \frac{x_k}{2}} \cdot e^{2\pi i \frac{x_{k+1}}{4}} \cdot \dots \cdot e^{2\pi i \frac{x_n}{2^{n-k+1}}} \right] |1\rangle \right)
$$

(Map each exponential term to the Gate Operator that produces it acting on input $|x_k\rangle$)
*   $$e^{2\pi i \frac{x_k}{2}} \rightarrow H_k$$ (Hadamard on qubit $$k$$)
*   $$e^{2\pi i \frac{x_k}{2^m}} \rightarrow CP_{j \to k}$$ (Phase from qubit $$j$$ acting on $$k$$)

$$
= \bigotimes_{j=1}^n \left[ \left( \prod_{j=k+1}^n CP_{j \to k} \right) H_k |x_k\rangle \right]
$$

(Rearrange the Tensor Product of operators into a sequence of Circuit Layers applied to the whole input state $$|x_1 \dots x_n\rangle$$)

$$
= \left( \prod_{k=1}^n \left[ \left( \prod_{j=k+1}^n CP_{j \to k} \right) H_k \right] \right) |x_1 \dots x_n\rangle
$$

