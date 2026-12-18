# Emoji prediction

A university project from 2024: a small neural network that picks an emoji for a short sentence.

| Sentence | Predicted |
|---|---|
| Good joke | 😀 |
| You deserve this nice prize | 😀 |
| I did not have breakfast | 😩 (the right answer was 🍴) |

## How it works

Each word becomes a vector from GloVe (50 numbers per word), and a two-layer LSTM network reads the sentence and picks one of five emojis: ♥️ 😐 😀 😩 🍴

## Result

62.5% correct on 56 test sentences, after training on only 132.

**Limit of this result:** the test sentences were also used to decide when to stop training, so the score on completely new sentences may be lower.

## Run it

1. Download `glove.6B.50d.txt` from the [GloVe page](https://nlp.stanford.edu/projects/glove/).
2. Put it, `train.csv` and `test.csv` (from `data/`) next to the notebook.
3. Open [`emoji_prediction.ipynb`](emoji_prediction.ipynb). It needs TensorFlow, pandas, scikit-learn and emoji.
