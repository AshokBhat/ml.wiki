## Batch gradient descent
* Gradient descent where all input [[training]] [[example]]s are used in each [[iteration]]

## FAQ
- What is batch gradient descent?
- How is it different from [[gradient descent]]?
- How is it different from [[stochastic gradient descent]]?
- How is it different from [[mini-batch gradient descent]]?
- When is it used?
- When is it not used?
- How does it affect the path to minima?

## FAQ with answers
- **What is batch gradient descent**?
  - Gradient descent where all input training examples are used in each iteration
- **How is it different from [[gradient descent]]**?
  - It is a form of gradient descent, where all input training examples are used in each iteration
- **How is it different from [[Stochastic gradient descent]]**?
  - Stochastic uses only 1 random example, whereas batch uses all
- **How is it different from [[Mini-batch gradient descent]]**?
  - Mini-batch uses a subset of input examples, not all.
- **When is it used**?
  - Small enough input datasets
- **When is it not used**?
  - Huge input datasets

![](https://i0.wp.com/www.holehouse.org/mlclass/17_Large_Scale_Machine_Learning_files/Image%20[15].png)

- **How does it affect the path to minima?**
  - With batch gradient descent, the path to the minima is usually the shortest.

## See also
* [[Gradient descent]] | [[Stochastic gradient descent]]
