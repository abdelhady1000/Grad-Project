# Dataset description

We provide here the dataset used in the *SemEval-2025 shared task 7 on Multilingual and Crosslingual Fact-Checked Claim Retrieval*, where the task was formulated as follows: Given social media posts, the goal is to retrieve the most relevant claims from a list of claims that were previously fact-checked.

We set up two subtasks for the shared task. In the *monolingual subtask*, matched posts and claims are always in the same language and the search pools for candidate claims are language specific to the post. In the *crosslingual subtask*, the search pool of candidate claims is not restricted and the matched claims can be in languages that are different from the post.

The dataset consists of the following parts:
* training and development set (`train_dev_set`)
* testing set (`test_set`)
* `scripts` to evaluate the monolingual and crosslingual retrieval as well as to load the dataset
* `baselines` containing test set predictions for BM25, GTR-T5-Large, Paraphrase-Multilingual-MPNet-Base-v2, and Multilingual-E5

## Training and development set

It consists of the following files:

`fact_checks.csv` - contains a subset of 153,743 fact-checks in 8 languages ('ara', 'deu', 'eng', 'fra', 'msa', 'por', 'spa', 'tha') covering all subtasks.

`posts.csv` - contains all monolingual train/dev posts and crosslingual train/dev posts (there is no overlap between the two subsets). It contains posts in 14 languages (8 mentioned above plus 'hin', 'kor', 'sin', 'tgl', 'urd', 'zho').

`pairs.csv` - contains all train pairs (monolingual and crosslingual)

`pairs_dev_monolingual.csv` - contains ground truth dev pairs for the monolingual subtask

`pairs_dev_crosslingual.csv` - contains ground truth dev pairs for the crosslingual subtask

`tasks.json` - JSON file containing a list of fact-check IDs, train post IDs and dev post IDs for each of the subtasks (monolingual - for 8 languages, crosslingual)

`monolingual_reference.json` - a ground truth used for evaluation of the monolingual subtask in the submission format. It contains dev post IDs and a list of matched fact-checks for each post ID

`crosslingual_reference.json` - a ground truth used for evaluation of the crosslingual subtask in the submission format. It contains dev post IDs and a list of matched fact-checks for each post ID


## Testing set

It consists of the following files:

`fact_checks.csv` - contains a subset of 272,447 fact-checks in 11 languages ('ara', 'deu', 'eng', 'fra', 'hin', 'msa', 'pol', 'por', 'spa', 'tha', 'tur') covering all subtasks.

`posts.csv` - contains all monolingual test posts and crosslingual test posts (there is no overlap between the two subsets). It contains posts in 14 languages (11 mentioned above plus 'ben', 'urd', 'zho').

`pairs_test_monolingual.csv` - contains ground truth dev pairs for the monolingual subtask

`pairs_test_crosslingual.csv` - contains ground truth dev pairs for the crosslingual subtask

`tasks.json` - JSON file containing a list of fact-check IDs and test post IDs for each of the subtasks (monolingual - for 10 languages, crosslingual)

`monolingual_reference.json` - a ground truth used for evaluation of the monolingual subtask in the submission format. It contains test post IDs and a list of matched fact-checks for each post ID

`crosslingual_reference.json` - a ground truth used for evaluation of the crosslingual subtask in the submission format. It contains test post IDs and a list of matched fact-checks for each post ID


## Data Format

The data format is the same across train/dev and test sets.

`fact_checks.csv` has four fields:

* `fact_check_id`
* `claim` - This contains the original claim, the translated text (see below) of the fact-check claim and the identified language.
* `instances` - Instances of the fact-check – a list of timestamps and URLs.
* `title` - This contains the original title, the translated text (see below) of the fact-check title and the identified language.


`posts.csv` has five fields:

* `post_id`
* `instances` - Instances of the post – a list of timestamps and what were the social media platforms.
* `ocr` - This is a list of texts and their translated versions (see below) of the OCR transcripts based on the images attached to the post.
* `verdicts` - This is a list of verdicts attached by Meta based on the professional fact-checkers' assessment (e.g., *False information*)
* `text` - This is the text and translated text (see below) of the text written by the user.


`pairs.csv` (as well as `pairs_[dev|test]_[monolingual|crosslingual].csv`) contains the mapping between fact checks and social media posts. It has two fields:

* `post_id`: the id of the post in the `posts.csv`
* `fact_check_id`: the id of the fact check in the `fact_checks.csv`


We also have the `tasks.json` file to indicate the train/development split and monolingual/crosslingual subtask split. The format of `tasks.json` in `train_dev_sets` is:

```{json}
{
    "monolingual": 
        {
            "specific-language": 
                {
                    "fact_checks":[...], 
                    "posts_train":[...], 
                    "posts_dev":[...]
                }
        }, 
    "crosslingual": 
        {
            "fact_checks":[...], 
            "posts_train":[...], 
            "posts_dev":[...]
        }
}
```

In `test_set`, the format of `tasks.json` is as follows:

```{json}
{
    "monolingual": 
        {
            "specific-language": 
                {
                    "fact_checks":[...], 
                    "posts_test":[...]
                }
        }, 
    "crosslingual": 
        {
            "fact_checks":[...], 
            "posts_test":[...]
        }
}
```

`fact_checks` contains a list of fact_check ids that belongs to this split (only this list of fact checks is used to restrict the retrieval search space). `posts_train` contains post ids that can be used for training. `posts_dev` contains post ids that are used for the developement set evaluation. Similarly, `posts_test` contains post ids that are used for the testing set evaluation.

### What is a translated text?
A tuple of text, its translation to English and detected languages, e.g., in the sample below we have an original Spanish text, its translation to English and finally the predicted language composition (spa = Spanish):

```
('Qué casualidad, no dejan ni un cabo suelto...., cuanto más confusión crean, cuanto más caos... mayor cosecha intenta sacar la siniestra. La izquierda, siempre con la mentira y la trampa por bandera.', ``What a coincidence, they don't leave a single end loose...., the more confusion they create, the more chaos... the bigger harvest the sinister tries to get. The left, always with lies and cheating as a flag.'', [('spa', 1.0)])
```

### API used for ocr and translation
We use following services to obtain transcripts and translations:

* *Google Vision API.* We use Google Vision API to extract text from images attached to the post. The API also returns a list of languages found in each image with their percentage.
* *Google Translate API.* We use Google Translate API to translate all the texts into English. The API also returns the most probable detected language.

## Data Loading

Example code how to load the dataset is provided in the `scripts` folder:

* `load_train_dev.py` loads the training and development data split together with the `tasks.json` to demonstrate data filtering for a particular task and language
* `load_test.py` loads the test data split together with the `tasks.json` to demonstrate data filtering for a particular task and language

The code can be reused and modified as needed.

## Evaluation

Scripts provided in the `scripts` folder can be used to evaluate the retrieved results:
* `monolingual_scoring.py` - evaluates performance on the monolingual subtask
* `crosslingual_scoring.py` - evaluates performance on the crosslingual subtask

The scoring files work with `monolingual_reference.json` and `crosslingual_reference.json` provided in the dataset folders. The results to evaluate need to be in the same JSON format (see `baselines` folder for examples).

To evaluate, you can run the scripts as follows:

```{bash}
$ python -m scripts.monolingual_scoring
$ python -m scripts.crosslingual_scoring
```