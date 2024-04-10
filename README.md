# About
This is simply a lmgtfy concept in Persian, hosted at http://bmbgk.ir

# Note
originally forked from re-lmgtfy but commpletely replace by another script


## Use Bmbgk in bash

Install :
```
$ bmbgk_source="https://raw.githubusercontent.com/jadijadi/re-lmgtfy/gh-pages/bashClient/bmbgk"
$ bmbgk_path=$(which bash | sed 's/bash/bmbgk/g')
$ curl -o $bmbgk_path -s $bmbgk_source
$ chmod +x $bmbgk_path
```

Use :
```
$ bmbgk how to srite bash script?
$ bmbgk <<< "how to srite bash script?"
$ echo "how to srite bash script?" | bmbgk
$ bmbgk
 Text: how to srite bash script?
```

Example Output :
```
Your Link: http://bmbgk.ir/?q=how%20to%20srite%20bash%20script%3f
```
