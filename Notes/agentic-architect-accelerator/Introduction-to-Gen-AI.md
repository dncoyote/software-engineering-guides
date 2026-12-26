# Introduction to Generative AI 
- Generative AI is a type of artificial intelligence technology that can produce various types of content, including text, imagery, audio, and synthetic data.
- AI is a branch of computer science that deals with the creation of intelligent agents and our systems that can reason, learn, and act autonomously.
- Machine learning is a subfield of AI. It is a program or system that trains a model from input data. The trained model can make useful predictions from new, never-before-seen data drawn from the same one used to train the model. This means that machine learning gives the computer the ability to learn without explicit programming.

### Supervised and Unsupervised Machine Learning Models
![Screenshot](../assets/supervisedvsunsupervised.jpg)
- Two of the most common classes of machine learning models are unsupervised and supervised ML models.
- The key difference between the two is that, with supervised models, we have labels. Labeled data is data that comes with a tag, like a name, a type, or a number. Unlabeled data is data that comes with no tag.
- Unsupervised problems are all about discovery, about looking at the raw data and seeing if it naturally falls into groups.
- In supervised learning, testing data values, x, are input into the model. The model outputs a prediction and compares it to the training data used to train the model.
- If the predicted test data values and actual training data values are far apart, that is called error.
- The model tries to reduce this error until the predicted and actual values are closer together. This is a classic optimization problem.

### GenAI as a subset of Deep Learning
- Deep learning is a type of machine learning that uses artificial neural networks, allowing them to process more complex patterns than machine learning.
- Artificial neural networks are inspired by the human brain. Like your brain, they are made up of many interconnected nodes, or neurons, that can learn to perform tasks by processing data and making predictions.
- Deep learning models typically have many layers of neurons, which allows them to learn more complex patterns than traditional machine learning models.
- Neural networks can use both labeled and unlabeled data.
- This is called semi-supervised learning.
- In semi-supervised learning, a neural network is trained on a small amount of labeled data and a large amount of unlabeled data.
- The labeled data helps the neural network to learn the basic concepts of the tasks, while the unlabeled data helps the neural network to generalize to new examples.
- GenAI is a subset of deep learning, which means it uses artificial neural networks, can process both labeled and unlabeled data, using supervised, unsupervised, and semisupervised methods.
- Large language models are also a subset of deep learning.
- Deep learning models or machine learning models in general can be divided into two types, generative and discriminative.
- A discriminative model is a type of model that is used to classify or predict labels for data points.
- Discriminative models are typically trained on a data set of labeled data points, and they learn the relationship between the features of the data points and the labels.
- Once a discriminative model is trained, it can be used to predict the label for new data points.
- A generative model generates new data instances based on a learned probability distribution of existing data.
- Generative models generate new content.
- To summarize, generative models can generate new data instances, and discriminative models discriminate between different kinds of data instances.

### Is it GenAI or not?
![Screenshot](../assets/genaiornot.jpg)
- It is Gen AI when the output is natural language, like speech or text, audio, or an image
- It is not Gen AI when the output, or y, or label, is a number or a class.
- Visualizing this mathematically would look like this y = f(x)
    - y is model output, x is input data, f is Model.
![Screenshot](../assets/genaiornot1.jpg)
- If the y is a number, like predicted sales, it is not generative AI.
- If y is a sentence, like define sales, it is generative, as the question would elicit a text response.

### Defining GenAI  
- Gen AI is a type of artificial intelligence that creates new content based on what it has learned from existing content.
- The process of learning from existing content is called training and results in the creation of a statistical model.
- When given a prompt, GenAI uses a statistical model to predict what an expected response might be. And this generates new content.
- It learns the underlying structure of the data and can then generate new samples that are similar to the data it was trained on.
- Generative language models are pattern-matching systems. They learn about patterns based on the data that you provide.

### Transformers, Hallucinations, and Prompts
- A Transformer model consists of an encoder and a decoder. The encoder encodes the input sequence and passes it to the decoder, which learns how to decode the representations for a relevant task.
- Hallucinations are words or phrases that are generated by the model that are often nonsensical or grammatically incorrect. Hallucinations can be caused by a number of factors, like when the model is not trained on enough data, is trained on noisy or dirty data, is not given enough context, or is not given enough constraints. Hallucinations can be a problem for transformers because they can make the output text difficult to understand. They can also make the model more likely to generate incorrect or misleading information.
- A prompt is a short piece of text that is given to a Large Language Model, or LLM, as input. And it can be used to control the output of the model in a variety of ways.
- Prompt design is the process of creating a prompt that will generate the desired output from an LLM.

### GenAI Model Types 
- Text to Text - Text-to-text models take a natural language input and produce text output. These models are trained to learn the mapping between a pair of texts, for example, translating from one language to others.
- Text to Image - Text-to-image models are trained on a large set of images, each captioned with a short text description. Diffusion is one method used to achieve this.
- Text to Video - Text-to-video models aim to generate a video representation from text input. The input text can be anything from a single sentence to a full script. And the output is a video that corresponds to the input text.
- Text to 3D - Similarly, text-to-3D models generate three-dimensional objects that correspond to a user's text description for use in games or other 3D worlds.
- Test to Task - Text-to-task models are trained to perform a defined task or action based on text input. This task can be a wide range of actions, such as answering a question, performing a search, making a prediction, or taking some sort of action. For example, a text-to-text model could be trained to navigate a web user interface or make changes to a dock through a graphical user interface.
- Foundation Model - This is a large AI model pre-trained on a vast quantity of data designed to be adapted or fine tuned to a wide range of downstream tasks, such as sentiment analysis, image captioning, and object recognition.
    - Foundation models have the potential to revolutionize many industries, including health care, finance, and customer service. They can even be used to detect fraud and provide personalized customer support. 
    
