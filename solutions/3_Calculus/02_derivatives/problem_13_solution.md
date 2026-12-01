# Exercise 13. A Multi-Layer Composition

## Question

For

$$
f(x)=e^{\sin(x^2)}
$$

compute the derivative. First write the layers

$$
x\longrightarrow x^2\longrightarrow \sin(x^2)\longrightarrow e^{\sin(x^2)}
$$

and explain why differentiation moves through them in the reverse order.

## Solution

The composition has the following layers.

$$
x\longrightarrow x^2\longrightarrow \sin(x^2)\longrightarrow e^{\sin(x^2)}
$$

The chain rule first differentiates the outermost exponential with respect to its input, then the sine with respect to its input, and finally the square with respect to $x$. Each step converts a derivative with respect to one input into a derivative with respect to the input of the next inner layer.

$$
f'(x)=e^{\sin(x^2)}\cos(x^2)(2x)=2xe^{\sin(x^2)}\cos(x^2)
$$

