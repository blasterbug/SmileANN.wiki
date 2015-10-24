# neuron  
Define an Artificial Neuron based on the McCulloch-Pitts (MCP) neuron model.  
  
Generate pydoc by running :  
`$ pydoc -w neuron`
 - __Author__: Benjamin Sientzoff 
 - __Version__: 0.3b
 - __License__: GNU GENERAL PUBLIC LICENSE V.2, June 1991

## Variables
 - `exp`: <built-in function exp>
 - `shuffle`: <bound method Random.shuffle of <random.Random object at 0x28d4e10>>
 - `uniform`: <bound method Random.uniform of <random.Random object at 0x28d4e10>>

## Functions
### def `read_facit(facit_file_name)`
Get the answer of a test from a file and store it in a dictionary  
  
:param facit_file_name: name of the file containing answer of the training set  
:return: dictionary storing for each images the answer
### def `read_images(test_file_name)`
Create a dictionary to stored images from a given file  
  
:param test_file_name: File name which stores the images  
:return: dictionary image_name -> image
### def `sigmoid(t)`
the sigmoid function is a mathematical function having an "S" shape  
(sigmoid curve).  
  
:param t: The parameter of the function  
:return: sigmoid( t )

## Classes

### class `ANN()`
An Artificial Neuronal Network to recognize faces

### class `Neuron()`
Define an Artificial Neuron also called perceptron based on the  
McCulloch-Pitts (MCP) neuron model.

### Methods:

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
