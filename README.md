# Amharic speech recognition

Whisper, a speech recognition model from OpenAI, fine-tuned on about 11 hours of Amharic recordings and compared before and after.

Whisper knows over 90 languages, but it was trained on very little Amharic and usually writes nonsense for it. With a few thousand recordings and a free GPU, this project cut its word error rate from 210% to 44%.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/abigiyaayele/amharic-speech-recognition/blob/main/notebooks/finetune_whisper_amharic.ipynb)

## How it works

1. Load [Whisper small](https://huggingface.co/openai/whisper-small), which has about 242 million weights.
2. Transcribe 200 test recordings and count the mistakes.
3. Train every weight on Amharic recordings, and keep the version that does best on separate validation recordings.
4. Transcribe the same 200 test recordings again and compare.

## Data

The Amharic part of [FLEURS](https://huggingface.co/datasets/google/fleurs), which is people reading sentences aloud. It is shared under a CC BY 4.0 license.

| Part | Recordings | Hours | Used for |
|---|---|---|---|
| Training | 3,163 | 11.1 | learning |
| Validation | 223 | 0.7 | choosing the best version, with 48 recordings |
| Test | 516 | 1.6 | the scores below, with 200 recordings |

No sentence appears in more than one part. Eight training recordings are left out because they are longer than Whisper can take.

## Results

Training for 1,600 steps on a free Colab T4 GPU took Whisper from unusable to mostly readable Amharic. Scores are on 200 test recordings the model never trained on.

| | Before | After |
|---|---|---|
| Word error rate (WER) | 210.1% | **44.2%** |
| WER, same sounds merged | 210.1% | **42.8%** |
| Character error rate (CER) | 202.1% | **14.9%** |

Lower is better. The scores can go above 100% when a model writes many extra words.

**Why "same sounds merged"?** Amharic has letters that sound the same, such as ሰ and ሠ, and people spell the same word with either one. This score does not count those as mistakes.

### Examples

"In nature, plants look their best, so resist the temptation to remove even one specimen."

| | |
|---|---|
| Expected | በተፈጥሮ ውስጥ ሲሆኑ እፅዋት ምርጥ ሆነው ስለሚታዩ አንድ ናሙና እንኳን የማስወገድ ሙከራውን ይቃወሙ |
| Before | בטפת ראוסטסי הונו, איזו עט מרט אהונאוס למיטאיו, אנד נמונה אנכון ים אסוקד מוקראון יקאו המו. |
| After | በተፈጥሮ ውስጥ ሲሆኑ እፅዋት **ምር ጥሆናው** ስለሚታዩ አንድ ናሙና እንኳን የማስወገድ ሙከራውን ይቃወሙ |

"So the note may have been added only as a label."

| | |
|---|---|
| Expected | ስለዚህ ፣ ማስታወሻው እንደ መለያ ብቻ የታከለ ሊሆን ይችላል |
| Before | סלזי, מסטاشיו, אין דם הילהבץ'ה יתקלן ניהון, אישלן. |
| After | ስለዚህ **ማስታዋሻው እንደመለያ** ብቻ የታከለ ሊሆን **ይችላን** |

Before training, Whisper mostly wrote the Amharic sounds in Hebrew letters.

### Common mistakes

These come from reading 10 of the 200 transcripts.

- **Spaces in the wrong place:** ምርጥ ሆነው became ምር ጥሆናው. Almost every letter is right, but both words count as wrong.
- **One wrong letter or vowel:** የመሬት became የምሬት. This is the main reason WER is so much higher than CER.
- **Names and foreign words:** አርስቶትል (Aristotle) became አሪስቶችል.
- **Numbers:** the expected text has 6.5 in digits. The model tried to write it in words and got them wrong.

## Run it

1. Open the notebook in Colab with the button above and choose a T4 GPU.
2. Choose **Runtime > Run all** and allow access to Google Drive, where the model and `results.json` are saved. It needs about 5 GB of free space.

If Colab disconnects, run it again and training continues from the last save.

## Limits

- The recordings are people reading calmly. Expect more mistakes with everyday speech, noise or strong accents.
- All the test and validation speakers are labelled female, so the scores say little about male voices.
- Whisper writes most Amharic letters as three separate pieces, which makes it slower and harder to train than for English.
- This is a learning project. A larger model trained on more Amharic does better: [BuzzASR Amharic](https://huggingface.co/BuzzASR/amharic) reports 33.9% WER on FLEURS. The two scores were not measured in exactly the same way.

## Author

[abigiyaayele](https://github.com/abigiyaayele)
