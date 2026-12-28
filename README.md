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

The first is one of the best transcripts, with 15% WER. The second, at 50%, is closer to a typical one.

Before training, Whisper mostly wrote the Amharic sounds in Hebrew letters.

### Common mistakes

From all 200 test transcripts, which contain 1,508 word errors. None of the 200 is completely correct, so the text always needs checking.

- **One or two wrong letters:** the most common mistake. In about a third of the errors the word is only one letter off, and in over half it is one or two. This is why WER is so much higher than CER.
- **Wrong vowel:** when one letter is swapped for another, it is usually the right consonant with a different vowel, such as ውሃ written as ወሃ.
- **Words joined or split:** about 4 in 10 errors are in places where the model wrote a different number of words, such as ምርጥ ሆነው written as ምር ጥሆናው. Most of these have wrong letters too.
- **Numbers:** only 19 of the 56 numbers written in digits came out right. For example, 2011 became 1911.
- **Names and foreign words:** አርስቶትል (Aristotle) became አሪስቶችል.

### Did it train long enough?

| Step | Validation loss | Validation CER |
|---|---|---|
| 400 | 0.229 | 20.8% |
| 800 | 0.159 | 14.1% |
| 1,200 | 0.145 | 12.5% |
| 1,600 | 0.146 | 12.0% |

Most of the improvement came early. By the end the loss had stopped falling and CER was improving only slightly, so more recordings or a larger model would probably help more than extra steps.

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
