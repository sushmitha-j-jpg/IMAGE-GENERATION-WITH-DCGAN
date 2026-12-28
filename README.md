
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Image Generation with DCGAN</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: #f4f6fb;
    color: #263238;
    line-height: 1.7;
}

header {
    background: linear-gradient(135deg, #172554, #4338ca);
    color: white;
    padding: 65px 20px;
    text-align: center;
}

header h1 {
    font-size: 38px;
    margin-bottom: 10px;
}

header p {
    font-size: 18px;
    color: #dbeafe;
}

nav {
    background: #172554;
    padding: 15px;
    text-align: center;
    position: sticky;
    top: 0;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 0 12px;
    font-size: 14px;
}

nav a:hover {
    color: #93c5fd;
}

.container {
    max-width: 1050px;
    margin: auto;
    padding: 25px 20px;
}

section {
    background: white;
    padding: 28px;
    margin: 25px 0;
    border-radius: 12px;
    box-shadow: 0 3px 15px rgba(0,0,0,0.06);
}

h2 {
    color: #3730a3;
    margin-bottom: 15px;
    border-bottom: 2px solid #e0e7ff;
    padding-bottom: 8px;
}

h3 {
    color: #4338ca;
    margin: 15px 0 8px;
}

p {
    margin-bottom: 12px;
}

ul, ol {
    padding-left: 25px;
}

li {
    margin-bottom: 7px;
}

.cards {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 18px;
    margin-top: 20px;
}

.card {
    background: #eef2ff;
    padding: 20px;
    border-radius: 10px;
    border-left: 4px solid #4f46e5;
}

.card h3 {
    margin-top: 0;
}

pre {
    background: #172033;
    color: #dbeafe;
    padding: 20px;
    border-radius: 8px;
    overflow-x: auto;
    margin: 15px 0;
}

.badge {
    display: inline-block;
    background: #e0e7ff;
    color: #3730a3;
    padding: 7px 13px;
    border-radius: 20px;
    margin: 5px;
    font-size: 14px;
}

footer {
    background: #172554;
    color: white;
    text-align: center;
    padding: 25px;
    margin-top: 30px;
}

@media(max-width:600px) {
    header h1 {
        font-size: 28px;
    }

    nav a {
        display: inline-block;
        margin: 5px;
    }

    section {
        padding: 20px;
    }
}
</style>
</head>

<body>

<header>
    <h1>Image Generation with DCGAN</h1>
    <p>Deep Convolutional Generative Adversarial Network</p>
    <p>Deep Learning | Artificial Intelligence | Generative AI</p>
</header>

<nav>
    <a href="#overview">Overview</a>
    <a href="#objectives">Objectives</a>
    <a href="#architecture">Architecture</a>
    <a href="#dataset">Dataset</a>
    <a href="#workflow">Workflow</a>
    <a href="#setup">Setup</a>
    <a href="#applications">Applications</a>
</nav>

<div class="container">

<section id="overview">
    <h2>📌 Project Overview</h2>

    <p>
        Image Generation with DCGAN is a deep learning project
        that uses Generative Adversarial Networks (GANs) to
        generate new artificial images based on patterns learned
        from an existing image dataset.
    </p>

    <p>
        The project consists of two neural networks: a Generator
        and a Discriminator. The Generator creates new images
        using random noise, while the Discriminator evaluates
        whether an image is real or generated.
    </p>

    <p>
        Both networks compete during training to improve the
        quality and realism of generated images.
    </p>
</section>

<section id="objectives">
    <h2>🎯 Project Objectives</h2>

    <ul>
        <li>Understand the working of Generative Adversarial Networks.</li>
        <li>Develop Generator and Discriminator neural networks.</li>
        <li>Train a DCGAN model using an image dataset.</li>
        <li>Generate new images using learned image features.</li>
        <li>Improve image quality through stable training techniques.</li>
        <li>Visualize and evaluate generated images.</li>
    </ul>
</section>

<section id="architecture">
    <h2>🧠 Project Architecture</h2>

    <div class="cards">

        <div class="card">
            <h3>1. Generator</h3>
            <p>
                The Generator takes random noise as input and
                transforms it into artificial images using
                convolutional neural network layers.
            </p>
        </div>

        <div class="card">
            <h3>2. Discriminator</h3>
            <p>
                The Discriminator receives real and generated
                images and learns to distinguish between them.
            </p>
        </div>

        <div class="card">
            <h3>3. Adversarial Training</h3>
            <p>
                Both networks are trained together. The Generator
                attempts to produce realistic images, while the
                Discriminator improves its ability to identify
                generated images.
            </p>
        </div>

    </div>
</section>

<section>
    <h2>⚙️ Technologies Used</h2>

    <div>
        <span class="badge">Python</span>
        <span class="badge">TensorFlow</span>
        <span class="badge">Keras</span>
        <span class="badge">NumPy</span>
        <span class="badge">Matplotlib</span>
        <span class="badge">Streamlit</span>
        <span class="badge">Jupyter Notebook</span>
        <span class="badge">Google Colab</span>
    </div>
</section>

<section id="dataset">
    <h2>📊 Dataset</h2>

    <h3>MNIST Dataset</h3>
    <ul>
        <li>Contains handwritten digit images.</li>
        <li>Includes digits from 0 to 9.</li>
        <li>Suitable for learning basic image generation.</li>
    </ul>

    <h3>Fashion-MNIST Dataset</h3>
    <ul>
        <li>Contains grayscale clothing images.</li>
        <li>Includes different categories of fashion items.</li>
        <li>Suitable for experimenting with more complex patterns.</li>
    </ul>
</section>

<section id="workflow">
    <h2>🔄 Working Process</h2>

    <ol>
        <li>Collect the image dataset.</li>
        <li>Load and preprocess the images.</li>
        <li>Normalize pixel values.</li>
        <li>Develop the Generator network.</li>
        <li>Develop the Discriminator network.</li>
        <li>Combine both networks into the DCGAN architecture.</li>
        <li>Train the model using adversarial learning.</li>
        <li>Generate new images from random noise.</li>
        <li>Visualize and evaluate the generated results.</li>
    </ol>
</section>

<section>
    <h2>📂 Project Structure</h2>

<pre>
Image-Generation-DCGAN/
│
├── dataset/
│
├── models/
│   ├── generator.py
│   ├── discriminator.py
│   └── dcgan.py
│
├── outputs/
│   └── generated_images/
│
├── notebooks/
│   └── dcgan_training.ipynb
│
├── app.py
├── requirements.txt
├── README.md
└── .gitignore
</pre>
</section>

<section id="setup">
    <h2>💻 Installation and Setup</h2>

    <h3>Step 1: Clone the Repository</h3>
<pre>
git clone https://github.com/sushmitha-j-jpg/IMAGE-GENERATION-WITH-DCGAN.git
</pre>

    <h3>Step 2: Navigate to the Project</h3>
<pre>
cd IMAGE-GENERATION-WITH-DCGAN
</pre>

    <h3>Step 3: Install Required Libraries</h3>
<pre>
pip install -r requirements.txt
</pre>

    <h3>Step 4: Run Jupyter Notebook</h3>
<pre>
jupyter notebook
</pre>

    <p>
        Open the dcgan_training.ipynb notebook and execute
        the cells in order.
    </p>
</section>

<section>
    <h2>📦 Requirements</h2>

<pre>
tensorflow
numpy
matplotlib
streamlit
pillow
jupyter
notebook
</pre>
</section>

<section>
    <h2>📈 Expected Results</h2>

    <ul>
        <li>Generate new artificial images.</li>
        <li>Learn visual patterns from the training dataset.</li>
        <li>Produce images resembling the original dataset.</li>
        <li>Display generated images for visual evaluation.</li>
        <li>Show improvements in generated image quality during training.</li>
    </ul>
</section>

<section>
    <h2>🚀 Future Enhancements</h2>

    <ul>
        <li>Generate higher-resolution images.</li>
        <li>Experiment with different image datasets.</li>
        <li>Improve Generator and Discriminator architectures.</li>
        <li>Implement advanced GAN training techniques.</li>
        <li>Develop an interactive web application.</li>
        <li>Explore conditional image generation.</li>
    </ul>
</section>

<section id="applications">
    <h2>🌟 Applications</h2>

    <ul>
        <li>Artificial image generation.</li>
        <li>Computer vision research.</li>
        <li>Synthetic dataset creation.</li>
        <li>Digital art generation.</li>
        <li>Deep learning experimentation.</li>
        <li>Image augmentation.</li>
    </ul>
</section>

<section>
    <h2>📌 Conclusion</h2>

    <p>
        This project demonstrates the application of Deep
        Convolutional Generative Adversarial Networks in
        artificial image generation.
    </p>

    <p>
        By combining Generator and Discriminator networks,
        the system learns image patterns and produces new
        images based on the training data.
    </p>

    <p>
        The project provides practical experience in deep
        learning, convolutional neural networks and generative AI.
    </p>
</section>

<section>
    <h2>👩‍💻 Project Information</h2>

    <p><strong>Project Title:</strong> Image Generation with DCGAN</p>
    <p><strong>Domain:</strong> Artificial Intelligence and Deep Learning</p>
    <p><strong>Framework:</strong> TensorFlow / Keras</p>
    <p><strong>Language:</strong> Python</p>
    <p><strong>Development Platform:</strong> Google Colab</p>
    <p><strong>Project Type:</strong> Deep Learning and Generative AI</p>
</section>

</div>

<footer>
    <p>Developed as an Academic Deep Learning Project</p>
    <p>Image Generation with DCGAN © 2026</p>
</footer>

</body>
</html>

