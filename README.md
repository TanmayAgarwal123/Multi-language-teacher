# Multi-Language Teacher ("Flashy")

A desktop flash-card app, built with Python and Tkinter, for learning vocabulary across several languages. A card shows a word, then flips to show its translations. Words you mark as known are removed from the deck.

## How it works

- The deck is read with pandas from a CSV in `data/`. Each row is one word in several languages.
- `next_card()` picks a random word, shows the front of the card (`images/card_front.png`) and schedules a flip.
- `flip_card()` switches to the back of the card (`images/card_back.png`) and shows the translations.
- The ✅ button calls `is_known()`, which removes the word from the deck and saves the remaining words back to `words_to_learn.csv`, so progress survives a restart.
- The ❌ button just moves to the next card.

## Word lists

| File | Languages |
|---|---|
| `data/words_to_learn.csv` | French, English, German, Spanish |
| `data/words_to_learn1.csv` | English, Spanish, French, German, Arabic, Japanese, Chinese, Tamil, Hindi |

## Run it

```bash
git clone https://github.com/TanmayAgarwal123/Multi-language-teacher.git
cd Multi-language-teacher
pip install pandas
python main.py
```

`main.py` was written inside a larger course folder, so its file paths start with that folder's name. Before running, change the paths in `main.py` to point at `data/words_to_learn.csv` and the files in `images/`.

## Tech

Python, Tkinter, pandas.

A web (Flask) version of the same idea is in [language-teacher](https://github.com/TanmayAgarwal123/language-teacher).

## License

See [LICENSE](LICENSE).
