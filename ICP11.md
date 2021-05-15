Welcome to the ICP11 wiki

Description:

In this ICP, we saw how autoencoders and CNN's can be trained and evaluated.

Objective:

Our goal for this one was to train our own CNN on a different dataset than the one that was used in the demo code.

Conclusion:

i. What I learned I've done most of what we covered this ICP in the past, but it was still a good review. I did learn from online resources the ways in which you can improve your model's performance

ii. What challenges I faced I initially struggled with obtaining a better accuracy on my model. However, there were plenty of good resources online for how it can be done.

Delivarables

a. Accuracy

I ended up with an accuracy of 66%, which admittedly isn't awesome. However, I did obtain that after modifying the model architecture, and it improved by 8%.

b. Dataset

The dataset I chose to use was CIFAR10, which is a dataset created by Canadian Institute For Advanced Research that has 10 classes. The images are relatively small at 32x32, but they are RGB. I selected this as it is often used for training neural networks, and given the small image size, the training didn't take too long.

c. Hyperparameters/Architecture

I ended up tweaking the number of filters to 32 from 8, as I thought a value of 8 might be bottlenecking it somewhat. Also the images were larger and contained more information (since they were RGB). The other two hyperparameters, filter size and pool size, remained at 3 and 2, respectively.

My model's architecture is as follows: `[54] model.summary() Model: "sequential_4"






In this ICP we will build 2 feed forward network.
Auto Encoder
CNN
Data Set
The MNIST database of handwritten digits. Training set of 60,000 examples, and a test set of 10,000 examples
Auto Encoders:
Data compression is a big topic that’s used in computer vision, computer networks, computer architecture, and many other fields.The point of data compression is to convert our input into a smaller representation that we recreate, to a degree of quality. This smaller representation is what would be passed around, and, when anyone needed the original, they would reconstruct it from the smaller representation.Autoencoders are unsupervised neural networks that use machine learning to do this compression



CNN
The Problem: MNIST digit classification
We’re going to tackle a classic introductory Computer Vision problem: MNIST handwritten digit classification. It’s simple: given an image, classify it as a digit
Each image in the MNIST dataset is 28x28 and contains a centered, grayscale digit. Our CNN will take an image and output one of 10 possible classes (one for each digit)

[[https://github.com/rasheedalhazmi/PythonUMKCClass/blob/main/ICP11/Screenshots/Screen%20Shot%202021-05-15%20at%209.54.26%20AM.png]]



We pass an array of inputs to predict() and it returns an array of outputs.
The output of our network is 10 probabilities (because of softmax), so we’ll use np.argmax() to turn those into actual digits.

[[https://github.com/rasheedalhazmi/PythonUMKCClass/blob/main/ICP11/Screenshots/Screen%20Shot%202021-05-15%20at%209.54.45%20AM.png]]



Like before, we’ll normalize the image pixel values from [0, 255] to [-0.5, 0.5]
Also, we don't need to reshape the images as they're already 32x32x3 (because they are colored)

[[https://github.com/rasheedalhazmi/PythonUMKCClass/blob/main/ICP11/Screenshots/Screen%20Shot%202021-05-15%20at%209.55.09%20AM.png]]




Results:

[[https://github.com/rasheedalhazmi/PythonUMKCClass/blob/main/ICP11/Screenshots/Screen%20Shot%202021-05-15%20at%209.55.34%20AM.png]]
