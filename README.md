# Fake-news-detection-with-Machine-learning

A notebook-based machine learning project that classifies news articles using text preprocessing and a bidirectional LSTM model.

## Project at a glance

The notebooks combine article titles and text, clean and tokenize the content, explore the dataset with charts and word clouds, then train and evaluate a binary classifier. In the current code, `0` represents fake news and `1` represents real news.

## Repository files

| File | Contents |
| --- | --- |
| [Fake_News_Detection.ipynb](Fake_News_Detection.ipynb) | Main analysis, training, and evaluation notebook. |
| [Fake_News_Detection_WorkingCode.ipynb](Fake_News_Detection_WorkingCode.ipynb) | A second copy of the same workflow with saved outputs. |
| [Working Code.py](Working%20Code.py) | Two notebook-style package installation commands. |
| [new.ipynb](new.ipynb) | A small introductory notebook that prints a greeting. |

## How to explore the project

1. Open [Fake_News_Detection.ipynb in Google Colab](https://colab.research.google.com/github/boywithdragons/Fake-news-detection-with-Machine-learning/blob/main/Fake_News_Detection.ipynb).
2. Provide the dataset files named `True.csv` and `Fake.csv` in the notebook's working directory. They are required by the code and are not included in this repository.
3. Run the notebook cells in order to install dependencies, prepare the text, train the model, and view the evaluation output.

The notebook uses Python, pandas, NumPy, NLTK, Gensim, TensorFlow/Keras, scikit-learn, Matplotlib, Seaborn, Plotly, and WordCloud. It also installs `jupyterthemes` for plot styling.

## Workflow

1. Load the real and fake news CSV files and combine each article's title and text.
2. Remove stop words and prepare cleaned text.
3. Explore subjects, article lengths, and common words.
4. Split the data into training and test sets; tokenize and pad the text.
5. Train a bidirectional LSTM classifier and examine accuracy and a confusion matrix.

## Results and limitations

The saved notebook output reports a test accuracy of approximately **99.87%** from one run. This is a recorded result, not a guaranteed result for a fresh run or evidence that the model can reliably verify real-world claims. The notebook does not set a random seed, and this repository does not include the dataset files or a documented dataset source. The notebooks have not been updated or rerun as part of this README change.
