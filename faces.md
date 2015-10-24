faces
=====

A row of Artificial Neural Network (ANN)  
to recognize smiley faces as follow :  
* 1: Happy :)  
* 2: Sad :(  
* 3: Mischievous >)  
* 4: Mad >(  
The files containing images *must* use the given format, the name  
of the image follow by the pixel grey-scale value for each pixels.  
  
Generate pydoc by running :  
$ pydoc -w faces

* __Author__: Benjamin Sientzoff 
* __Version__: 0.1
* __License__: GNU GENERAL PUBLIC LICENSE V.2, June 1991

Variables
----------

* `shuffle`: <bound method Random.shuffle of <random.Random object at 0x1f62560>>

Functions
----------

### def `read_facit(facit_file_name)`

Get the answer of a test from a file and store it in a dictionary  
  
:param facit_file_name: name of the file containing answer of the training set  
:return: dictionary storing for each images the answer
### def `read_images(test_file_name)`

Create a dictionary to stored images from a given file  
  
:param test_file_name: File name which stores the images  
:return: dictionary image_name -> image

Classes
----------

### class `ANN()`

An Artificial Neuronal Network to recognize faces

Methods:

#### def `__init__()`



#### def `recognize(faces)`

Recognize faces  
  
:param faces: the test set to be used on the ANN  
:return: dictionnary containing for each faces name the recognized face

#### def `train(training_set, answers, learning_rate=0.005)`

Train an Artificial Neural Network  
  
:param training_set: the inputs for the training  
:param answers: the desired outputs for the training set  
:param learning_rate: Learning rate for the training (default 0.005)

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

