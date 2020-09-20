# Building material 

You don't need to read this **"Building material"** section if you do not build material by yourself. Most likely you will download exported ANKI packages or raw text files which are ready to be imported by ANKI. Please go directly to next section: **Import and use ANKI.**

## Environment requirement

### Install python3 with below pip-packages: 

```
google-cloud-texttospeech
jieba
pyyaml
anki
texttable
```

### Register google cloud text-to-speech service 

The Google free TTS quota is pretty high. For general personal use, it's almost free. You can also choose Amazon Polly, Microsoft TTS instead. 

TTS is optional but it's highly recommended.


### Register ANKI account, install ANKI desktop application

Please register an account and download the desktop application from https://ankiweb.net/
<br>
Mobile application is optional.

### Install and configure **ankiLearnChinese** 

```
git clone https://github.com/limijd/ankiLearnChinese.git
```

Then modify "Config.yaml" to fit your enviroment (see: https://github.com/limijd/ankiLearnChinese/blob/master/Config.yaml) 

### Convert RAW material to TLM Model 

You can directly process raw material if it's in text format. However, TLM model is always recommended because it's going to be a format that can fully structurize the original learning material. It supports more different ANKI notes/cards to help your learn.

For example, for a text in 人教版语文二年级：https://github.com/limijd/ankiLearnChinese/blob/master/misc/SunYaEr.png
The TLM model will be: https://github.com/limijd/ankiLearnChinese/blob/master/misc/tlm_sunyaer.yaml

![TLM Example]( https://github.com/limijd/ankiLearnChinese/blob/master/misc/tlm_sunyaer.yaml)

Now please use "alc.py" to build ANKI from tlm_sunyaer.yaml 

`alc.py -iyt tlm_sunyaer.yaml`

See screenshot: https://raw.githubusercontent.com/limijd/ankiLearnChinese/master/misc/alc_screenshot.png

Three files will be produced by "alc.py", _**these are notes files need to be imported to ANKI.**_

```
tlm_sunyaer.anki.import.txt  => for words
tlm_sunyaer.anki.import.articles.txt => =for articles
tlm_sunyaer.anki.import.clozes.txt => for questions/clozes

```
See: 

https://raw.githubusercontent.com/limijd/ankiLearnChinese/master/misc/tlm_sunyaer.anki.import.txt
https://raw.githubusercontent.com/limijd/ankiLearnChinese/master/misc/tlm_sunyaer.anki.import.articles.txt
https://raw.githubusercontent.com/limijd/ankiLearnChinese/master/misc/tlm_sunyaer.anki.import.clozes.txt

# Import and use ANKI

## Prepare for importing 

All note types need to be present before importing any notes built from TLM model. This can be easily done by just importing below example deck.

https://github.com/limijd/ankiLearnChinese/blob/master/misc/tlm_example_deck.apkg

Save this file to local disc and using ANKI desktop application to import this deck. Then all current three needed note types (_**tlm_nt_word**_, _**tlm_nt_article**_, _**tlm_nt_cloze**_) will be automatically constructed. Card types will also be constructed at same time.

## Import the words/articles/questions

Now as the final step, in ANKI app, just import "tlm_sunyaer.anki.import.txt" for words, "tlm_sunyaer.anki.import.articles.txt" for articles, "tlm_sunyaer.anki.import.clozes" for questions/clozes.

Please carefully select "Type" for note type , and "deck" for the destination. Please always check "Allow HTML in fields".

Imported notes can be put into any deck, but the selected note type and import file need to match.

![import words](https://github.com/limijd/ankiLearnChinese/blob/master/misc/import_words.png?raw=true)
