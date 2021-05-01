**Problem-1:Add one more hidden layer to autoencoder**
-->In this task , we are adding hidden layers for both encoding and decoding layer in auto encoder network, which is a unsupervised machine learning technique , and used for both linear and non linear . it is used to convert multi dimension to single dimension and its flexible compare to PCA, which is used for only linear.

-> here we imported all required libraries , and also encoded input layer and reconstruction is done in decoding layer

-> model is created by mapping input to reconstructed layer.after training data . Below is the code and output we can see the layers are added to network

![](https://github.com/Sree261eee/ML6/blob/main/screenshot/1.JPG)


**Problem-2:Do the prediction on the test data and then visualize one of the reconstructed version of that test data. Also, visualize the same test data before reconstruction using Matplotlib**
-> here we are visualizing the original image from test data and also predicting the image and plotted that one too.we can see in the below screenshots


![](https://github.com/Sree261eee/ML6/blob/main/screenshot/2.JPG)

**Problem-3: Repeat the question 2 on the denoisening autoencoder**
->here , we have added noise to original images in order to change pixel values by sampling random values from Gaussian distribution by using np.random.normal().

->after training with noise data , and plotted images of both original and predicted as shown below


![](https://github.com/Sree261eee/ML6/blob/main/screenshot/3.JPG)

![](https://github.com/Sree261eee/ML6/blob/main/screenshot/3a.JPG)


**Problem-4:plot loss and accuracy using the history object**
Solution: In this task we plotted loss using history object as shown below


![](https://github.com/Sree261eee/ML6/blob/main/screenshot/4.JPG)


**Bonus: Visualize the compressed version of the input data in the middle layer**
Solution: In this task we have plotted compressed image of input data and below is the image covering original images, noisy images, and reconstructed images.

![](https://github.com/Sree261eee/ML6/blob/main/screenshot/Bonus.JPG)



Here I have attached video link: https://youtu.be/lwfYx7TFVuw


Thank you !!