# TensorFlow VPS Tutorial

Run **TensorFlow** on a VPS for testing or studying.

## 1. Install TensorFlow + Jupyter Notebook
Pull the official TensorFlow image with Jupyter Notebook preinstalled:

```bash
docker pull tensorflow/tensorflow:latest-jupyter
```

## 2. Setup Environment
Run the container and map your current folder into the container:

```bash
docker run -it -p 8888:8888 -v $(pwd):/tf/workdir tensorflow/tensorflow:latest-jupyter
```

### Explanation
- **`docker run`** → creates and runs a new container from the specified image (`tensorflow/tensorflow:latest-jupyter`).  
- **`-it`** → interactive mode, lets you use the container as if it were a shell session.  
- **`-p 8888:8888`** → forwards port 8888 on your host machine to port 8888 inside the container.  
- **`-v $(pwd):/tf/workdir`** → mounts your current host folder into the container at `/tf/workdir`.  
- **`tensorflow/tensorflow:latest-jupyter`** → the official TensorFlow image, latest version with Jupyter Notebook preinstalled.  

## 3. Access Jupyter Notebook
After starting the container, Jupyter will print out a URL with a token in the logs. Replace `127.0.0.1` with your **VPS IP** when opening it in your browser.  

Example:

```
http://<YOUR_VPS_IP>:8888/?token=xxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

<img width="1037" height="151" alt="image" src="https://github.com/user-attachments/assets/2cf8a37b-44c0-4e7b-9aac-e4ae6fa07f34" />

## 4. Notes
- Make sure port **8888** is open in your VPS firewall/security group.  
- Use `Ctrl + C` inside the container to stop Jupyter.  
- To persist data, keep your work inside the mounted folder (`$(pwd)` on the host ↔ `/tf/workdir` in the container).  

## 5. Quick Troubleshooting
- **Error: port 8888 already in use** → Run on another port, e.g. `-p 8890:8888`.  
- **Cannot access Jupyter** → Check if VPS firewall allows inbound traffic on port 8888.  
- **Accidentally closed the terminal** → Use `docker ps` to find the container ID and run `docker logs <ID>` to get the Jupyter token again.  

## 6. Example: Train a Simple MNIST Model
Once inside Jupyter Notebook, create a new Python notebook and run the following code to test TensorFlow:

```python
import tensorflow as tf
from tensorflow.keras import layers, models

# Load dataset
(x_train, y_train), (x_test, y_test) = tf.keras.datasets.mnist.load_data()
x_train, x_test = x_train / 255.0, x_test / 255.0

# Build model
model = models.Sequential([
    layers.Flatten(input_shape=(28, 28)),
    layers.Dense(128, activation='relu'),
    layers.Dropout(0.2),
    layers.Dense(10, activation='softmax')
])

# Compile model
model.compile(optimizer='adam',
              loss='sparse_categorical_crossentropy',
              metrics=['accuracy'])

# Train model
model.fit(x_train, y_train, epochs=5, validation_split=0.1)

# Evaluate
test_loss, test_acc = model.evaluate(x_test, y_test, verbose=2)
print("Test accuracy:", test_acc)
```

This will train a simple neural network on the MNIST dataset and report the test accuracy. If you see accuracy around **97–98%**, your TensorFlow + Jupyter setup is working correctly.

## 7. Save and Load Model (Optional)
You can also save the trained model into your mounted folder and load it back later:

```python
# Save model
model.save("/tf/workdir/mnist_model")

# Load model
loaded = tf.keras.models.load_model("/tf/workdir/mnist_model")
loss, acc = loaded.evaluate(x_test, y_test, verbose=0)
print("Restored model accuracy:", acc)
```

---

✅ Now you have a working TensorFlow + Jupyter environment on your VPS, ready for experiments, learning, and saving your models.
