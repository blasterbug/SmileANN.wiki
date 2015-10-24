neuron
======

Define an Artificial Neuron based on the McCulloch-Pitts (MCP) neuron model.  
  
Generate pydoc by running :  
$ pydoc -w neurom

* __Author__: Benjamin Sientzoff 
* __Version__: 0.3b
* __License__: GNU GENERAL PUBLIC LICENSE V.2, June 1991

Variables
----------

* `exp`: <built-in function exp>
* `uniform`: <bound method Random.uniform of <random.Random object at 0x2343c70>>

Functions
----------

### def `sigmoid(t)`

the sigmoid function is a mathematical function having an "S" shape  
(sigmoid curve).  
  
:param t: The parameter of the function  
:return: sigmoid( t )

Classes
----------

### class `Neuron()`

Define an Artificial Neuron also called perceptron based on the  
McCulloch-Pitts (MCP) neuron model.

Methods:

#### def `__init__(size)`

Create a neuron  
  
:param size: Size of the inputs i.e. the number of synapses, weights  
are randomly chosen

#### def `g(inputs)`

Activation function  
  
:param inputs: the inputs to process  
:return: activation state of the neuron

#### def `learn(inputs, output, learning_rate)`

Update the synapses weight to learn recognizing patterns  
  
:param inputs: the inputs to recognize  
:param output: the desired output regarding the inputs  
:param learning_rate: learning rate

