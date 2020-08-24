Neurons are the computing unit of neural networks, they transfer information from one to another. Based on the biological system, one can also say that they fire in different strengths. The amount of information these neurons pass on to adjacent neurons is mostly computed the following way: All inputs <img src="https://render.githubusercontent.com/render/math?math=x_{i}"> are weighted by <img src="https://render.githubusercontent.com/render/math?math=w_{i}">. A bias value _b_ is added. The result is then passed into an activation function _a_, which then results the output _y(x)_ that is passed on to the adjacent neurons. A mathematical represenation looks as following: <img src="https://render.githubusercontent.com/render/math?math=y(x) = a(\sum_{i} x_{i}w_{i} %2Bb)">  
Figure 2 shows a single neuron, its inputs, weights, bias and the output using its activation function.

![Neuron](https://user-images.githubusercontent.com/9079869/91080654-35076e00-e646-11ea-9919-5687a7934c88.png)
*Figure 2: A single neuron*

There are several activation functions available which will be explained next.