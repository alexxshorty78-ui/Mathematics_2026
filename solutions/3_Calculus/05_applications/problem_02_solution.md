# Exercise 2. Maximum Area of a Rectangle

## Question

A rectangle has perimeter $40$.

1. Write its area as a function of the length of one side.
2. Determine the domain of this function resulting from the geometry of the problem.
3. Find the dimensions that give the maximum area.
4. Justify that the point found actually gives a maximum.

## Solution

Let $x$ and $y$ denote the side lengths. The perimeter condition gives $2x+2y=40$, so $y=20-x$. Both side lengths must be positive, which gives the domain $0<x<20$. The area is

$$
A(x)=x(20-x)=20x-x^2.
$$

The derivative is $A'(x)=20-2x$, which vanishes only at $x=10$. It is positive for $x<10$ and negative for $x>10$ in the domain, so $x=10$ is the unique global maximizer. The rectangle has dimensions $10$ by $10$ and area $100$ square units.
