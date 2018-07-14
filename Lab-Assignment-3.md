### Name:Naga Sirisha Sunkara
### Class ID:34
### Team ID:4
### Technical partners details:
### Name:Vinay Santhosham
### Class ID:28

# Introduction
We have learnt about different deep learning algorithms and how to use tensor board like showing the graphs in tensor board.

# Objective
The main objective of this assignment is to implement the logistic regression and word embedding and show the graph in tensor board.

## Task1:
Logistic regression 

For this task we have chosen the MNIST dataset.We have changed the different hyper parameters and observed the accuracy.
The hyper parameters include optimizers,learning rate,number of steps,step size.

For the 4 optimizers we tried to change the number of steps,batch size,learning rate and observed the accuracy values.

### Observations:
For all the different optimizers implemented,we found that gradient descent optimizer got the highest accuracy of 92% for learning rate 0.9.But the value has decreased to 84% for learning rate of 0.01.
Adagrad Optimizer has the consistent accuracy of 91% for different different values of learning rate.

### Test Case 1: RMS Optimizer

Parameters:

![](https://github.com/sirisha1206/Python/blob/master/Lab/Lab3/Documentation/lr_param_1.PNG)

Accuracy Ouptput:

![](https://github.com/sirisha1206/Python/blob/master/Lab/Lab3/Documentation/lr_op_1.PNG)

Parameters:

![](https://github.com/sirisha1206/Python/blob/master/Lab/Lab3/Documentation/lr_param_2.PNG)

Accuracy Ouptput:

![](https://github.com/sirisha1206/Python/blob/master/Lab/Lab3/Documentation/lr_op_2.PNG)

Tensor Board:

![](https://github.com/sirisha1206/Python/blob/master/Lab/Lab3/Documentation/lr_tensorboard_1_rms.PNG)

### Test Case 2: AdaGrad Optimizer

Parameters:

![](https://github.com/sirisha1206/Python/blob/master/Lab/Lab3/Documentation/lr_param_3.PNG)

Accuracy Ouptput:

![](https://github.com/sirisha1206/Python/blob/master/Lab/Lab3/Documentation/lr_op_3.PNG)

Parameters:

![](https://github.com/sirisha1206/Python/blob/master/Lab/Lab3/Documentation/lr_param_4.PNG)

Accuracy Ouptput:

![](https://github.com/sirisha1206/Python/blob/master/Lab/Lab3/Documentation/lr_op_4.PNG)

Tensor Board:

![](https://github.com/sirisha1206/Python/blob/master/Lab/Lab3/Documentation/lr_tensorboard_2_adagrad.PNG)

### Test Case 1: Adam Optimizer

![](https://github.com/sirisha1206/Python/blob/master/Lab/Lab3/Documentation/lr_param_5.PNG)

Accuracy Ouptput:

![](https://github.com/sirisha1206/Python/blob/master/Lab/Lab3/Documentation/lr_op_5.PNG)

Parameters:

![](https://github.com/sirisha1206/Python/blob/master/Lab/Lab3/Documentation/lr_param_6.PNG)

Accuracy Ouptput:

![](https://github.com/sirisha1206/Python/blob/master/Lab/Lab3/Documentation/lr_op_6.PNG)

Tensor Board:

![](https://github.com/sirisha1206/Python/blob/master/Lab/Lab3/Documentation/lr_tensorboard_3_adam.PNG)

### Test Case 4: Gradient Descent Optimizer

Parameters:

![](https://github.com/sirisha1206/Python/blob/master/Lab/Lab3/Documentation/lr_param_7.PNG)

Accuracy Ouptput:

![](https://github.com/sirisha1206/Python/blob/master/Lab/Lab3/Documentation/lr_op_7.PNG)

Parameters:

![](https://github.com/sirisha1206/Python/blob/master/Lab/Lab3/Documentation/lr_param_8.PNG)

Accuracy Ouptput:

![](https://github.com/sirisha1206/Python/blob/master/Lab/Lab3/Documentation/lr_op_8.PNG)

Tensor Board:

![](https://github.com/sirisha1206/Python/blob/master/Lab/Lab3/Documentation/lr_tensorboard_4_gd.PNG)

## Task 2:

Word Embeddings

For this task we have chosen the ewik8 dataset in 'http://mattmahoney.net/dc/enwik8.zip' URL.We have changed the different hyper parameters like optimizers,learning rate,number of steps,step size and observed the loss.

### Observations:

We observed that Adam Optimizer has lowest loss(3) when the learning rate is low like 0.01 ,but loss has gone up on increasing the learning rate.Adagrad Optimizer also has the low loss of 2 which is very near to the Adam Optimizer.

### Test Case 1:

Parameters:

![](https://github.com/sirisha1206/Python/blob/master/Lab/Lab3/Documentation/we_parametrers_1.PNG)

Output:

![](https://github.com/sirisha1206/Python/blob/master/Lab/Lab3/Documentation/we_output_1.PNG)

Plot:

![](https://github.com/sirisha1206/Python/blob/master/Lab/Lab3/Documentation/we_fig_1.png)

### Test Case 2:

Parameters:

![](https://github.com/sirisha1206/Python/blob/master/Lab/Lab3/Documentation/we_parametrers_2.PNG)

Output:

![](https://github.com/sirisha1206/Python/blob/master/Lab/Lab3/Documentation/we_output_2.PNG)

Plot:

![](https://github.com/sirisha1206/Python/blob/master/Lab/Lab3/Documentation/we_fig_2.png)

### Test Case 3:

Parameters:

![](https://github.com/sirisha1206/Python/blob/master/Lab/Lab3/Documentation/we_parametrers_3.PNG)

Output:

![](https://github.com/sirisha1206/Python/blob/master/Lab/Lab3/Documentation/we_output_3.PNG)

Plot:

![](https://github.com/sirisha1206/Python/blob/master/Lab/Lab3/Documentation/we_fig_3.png)

### Test Case 4: Adam Optimizer

Parameters:

![](https://github.com/sirisha1206/Python/blob/master/Lab/Lab3/Documentation/we_parametrers_4.PNG)

Output:

![](https://github.com/sirisha1206/Python/blob/master/Lab/Lab3/Documentation/we_output_4.PNG)

Plot:

![](https://github.com/sirisha1206/Python/blob/master/Lab/Lab3/Documentation/we_fig_4.png)

Tensor Board:

![](https://github.com/sirisha1206/Python/blob/master/Lab/Lab3/Documentation/tensorboard_adam.PNG)

### Test Case 5:RMS Optimizer

Parameters:

![](https://github.com/sirisha1206/Python/blob/master/Lab/Lab3/Documentation/we_parametrers_5_rms.PNG)

Output:

![](https://github.com/sirisha1206/Python/blob/master/Lab/Lab3/Documentation/we_output_5.PNG)

Plot:

![](https://github.com/sirisha1206/Python/blob/master/Lab/Lab3/Documentation/we_fig_5.png)

Tensor Board:

![](https://github.com/sirisha1206/Python/blob/master/Lab/Lab3/Documentation/tensorboard_adagrad.PNG)

### Test Case 6:Gradient Descent Optimizer

Parameters:

![](https://github.com/sirisha1206/Python/blob/master/Lab/Lab3/Documentation/we_parametrers_6_gd.PNG)

Output:

![](https://github.com/sirisha1206/Python/blob/master/Lab/Lab3/Documentation/we_output_6.PNG)

Plot:

![](https://github.com/sirisha1206/Python/blob/master/Lab/Lab3/Documentation/we_fig_6.png)

Tensor Board:

![](https://github.com/sirisha1206/Python/blob/master/Lab/Lab3/Documentation/tensorboard_rms.PNG)

### Test Case 7:Adagrad Optimizer

Parameters:

![](https://github.com/sirisha1206/Python/blob/master/Lab/Lab3/Documentation/we_parametrers_7_adagrad.PNG)

Output:

![](https://github.com/sirisha1206/Python/blob/master/Lab/Lab3/Documentation/we_output_7.PNG)

Plot:

![](https://github.com/sirisha1206/Python/blob/master/Lab/Lab3/Documentation/we_fig_7.png)

Tensor Board:

![](https://github.com/sirisha1206/Python/blob/master/Lab/Lab3/Documentation/tensorboard_gd.PNG)

## Conclusion:

All the tasks have been implemented successfully.

[Source Code](https://github.com/sirisha1206/Python/tree/master/Lab/Lab3/Source)

[Video Link](https://youtu.be/yAxA4H8zgd4)
