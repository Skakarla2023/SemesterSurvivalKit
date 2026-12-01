# ANN

- ANN stands for Artificial Neural network.
- It is a computing system inspired by the functioning of human brain.
- Human brain consists of neurons that communicate with each other.
- Similarly, ANN consists of artificial neurons(nodes) that communicate with each other.
- ANN is mainly used for recognising patterns, making predictions and solving complex problems.

<img width="589" height="466" alt="image" src="https://github.com/user-attachments/assets/4d41a0be-f220-41a0-8217-2eaea5f3e00a" />

## Terminology of ANN

**1. Neuron**

- A neuron is the basic processing unit of an ANN.
- It receives inputs, processes them and produces an output. 

**2. Input**

- Input is the information given to the neural network.
- Example: Age, height, weight or pixels of an image.

**3. Weight**

- Weights represent the importance of each input.
- A higher weight means that the input has more influence on the output.
- Weights are adjusted during the learning process.

**4. Bias**

- Bias is an additional value added to the weighted sum of inputs.
- It helps the neuron adjust its output independently of the inputs.

**5. Activation function**

- An activation function decides whether a neuron should be activated or not.
- It converts the weighted sum into an output.
- It helps ANN learn complex patterns.
- Examples:
  - Sigmoid
  - ReLU (Rectified Linear Unit)
  - Tanh
  - Step function

**6. Learning rate**

- Learning rate determines how much the weights are changed during training.
- A high learning rate may cause unstable learning.
- A low learning rate may make learning very slow.

**7. Layers**

An ANN generally contains three types of layers:
- Input Layer: Receives data from the outside.
- Hidden Layer: Processes information and learns patterns.
- Output Layer: Produces the final result.


**8. Epoch**

- One epoch means passing the entire training dataset through the neural network once.

## Learning Laws

- Learning laws are rules that explain how ANN adjusts its weights to learn from the input data.
- The basic learning laws are:
  1. Hebb's learning law
  2. Perceptron learning law
  3. Delta learning law
 

### Hebb's learning law

- Hebb's learning law states that change in weight of a neuron is directly proportional to the product of input data and resulting output signal of a neuron.
- In simple words, a neuron receives input and produces output, and the weight change depends on both input and output.

<img width="536" height="232" alt="image" src="https://github.com/user-attachments/assets/d97334d2-6587-4e0e-842d-ddc92b22963a" />

<img width="551" height="102" alt="image" src="https://github.com/user-attachments/assets/0dc8d022-7409-4b51-93f4-6d5d20ba1a3a" />


### Perceptron Learning law

- Perceptron law adjusts the weights based on the difference between actual output and the desired output.
- In simple words, it compares the actual output and the predicted output, if the output is wrong , it updates the weights to improve the result.

<img width="543" height="301" alt="image" src="https://github.com/user-attachments/assets/3a30bdc5-2998-4ad8-8f9c-d59c798ed1f1" />

<img width="526" height="117" alt="image" src="https://github.com/user-attachments/assets/917f80b5-f0da-4d4b-9275-3d5554b81b77" />

### Delta Learning law

- Delta Learning law adjusts the weights based on the difference between actual output and predicted output, along with derivative of the activation function.
- In simple words, it calculates how much the output has gone wrong and uses the activation function to adjusts the weights.

<img width="563" height="231" alt="image" src="https://github.com/user-attachments/assets/560a7c8e-c5d6-4f09-b69f-d071276fdc61" />

<img width="523" height="209" alt="image" src="https://github.com/user-attachments/assets/a974ab10-cfe7-4b57-8078-476ec60e7c1b" />
