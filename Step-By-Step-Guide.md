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

tlm_sunyaer.yaml:

```
lesson: 人教版语文二年级
tag:  "#人教版语文二年级"

articles: 

- title: 笋芽儿
  paragraphs: |
    沙沙沙，沙沙沙。春雨姑娘在绿色的叶丛中弹奏着乐曲，低声呼唤着沉睡的笋芽儿:“笋芽儿，醒醒啊，春天来啦！”
    笋芽儿被叫醒了。她揉了揉眼睛，伸了伸懒腰，看看四周仍然一片漆黑，撒娇地说:“是谁在叫我啊？”
    轰隆隆！轰隆隆！雷公公把藏了好久的大鼓重重地敲了起来。他用粗重的嗓音呼唤着笋芽儿。
    笋芽儿扭动着身子，一个劲儿地向上钻。
    妈妈见了，忙给笋芽儿穿，上一件又一件衣服，还不停地唠叨:“别着凉，千万别着凉。”
    笋芽儿终于钻出了地面。她睁开眼睛一看，啊，多么明亮、多么美丽的世界啊！桃花笑红了脸，柳树摇着绿色的长辫子，小燕子叽叽喳喳地叫着....笋芽儿看看这儿，看看那儿，怎么也看不够。她高兴地说:“多美好的春光啊！我要快快长大！”
    春雨姑娘不断地爱抚她，滋润她。太阳公公照耀她，给她温暖。笋芽儿脱下一件件衣服，长成了一株健壮的竹子。她站在山冈上，自豪地喊着:“我长大啦！”
```

Now please use "alc.py" to build ANKI from tlm_sunyaer.yaml 

`alc.py -iyt tlm_sunyaer.yaml`

See screenshot: 

![alc_screenshot](https://raw.githubusercontent.com/limijd/ankiLearnChinese/master/misc/alc_screenshot.png)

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


# Learn in ANKI

## Screenthots

### Deck:

<img src="https://github.com/limijd/ankiLearnChinese/blob/master/misc/example_deck.png" alt="deck" width="300" height="533" style="border:5px solid black"></img>

### Read story by TTS:

<img src="https://github.com/limijd/ankiLearnChinese/blob/master/misc/example_read_story.png" alt="read store" width="300" height="533"></img>

### Read word card:

<img src="https://github.com/limijd/ankiLearnChinese/blob/master/misc/example_read_word.png" alt="read word" width="300" height="533"></img>

### Write word card:

<img src="https://github.com/limijd/ankiLearnChinese/blob/master/misc/example_write_word.png" alt="write word" width="300" height="533"></img>
