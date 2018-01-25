### Local Development / Testing

1. Clone this repo.
2. Linux:  
a) Debian (Ubuntu, Linux Mint, etc.): `sudo apt-get install python-dev libffi-dev libssl-dev`  
b) Arch Linux: `sudo pacman -S python2 libffi openssl`  
c) Fedora: `sudo yum install python-devel libffi-devel openssl-devel`  
Windows: These should already be pre-installed in your Python bundle.  
Mac/OS X:  
a) If you install Python using brew, the relevant headers are already installed for you. In other words, you don't need python-devel.  
b) `brew install pkg-config libffi`  
`export PKG_CONFIG_PATH=/usr/local/Cellar/libffi/3.0.13/lib/pkgconfig/` # May change with libffi version  
`pip install cffi`  
c) `brew install libtins`  
3. `pip install -r requirements.txt`
4. `python jarvis.py`
5. Visit the following URLs to see results:  
`http://localhost:5000/process/?q=<<YOUR_QUERY>>` returns the intent of the query.  
`http://localhost:5000/search/?q=<<YOUR_QUERY>>` returns the search result of the query.

* The "process" endpoint returns what module the system classifies your query e.g. a dictionary query, a song search, etc. Visit the following URLs to understand the output format:  
`http://localhost:5000/process/?q=tell%20me%20a%20joke`  
`http://localhost:5000/process/?q=time%20in%20seattle`  
`http://localhost:5000/process/?q=convert%2025%20usd%20to%20eur`  
> You can mock the results for local testing by adding your queries [here](https://github.com/swapagarwal/JARVIS-on-Messenger/blob/master/local/wit.json).
* The "search" endpoint returns the actual bot output, which you get when you interact with the bot using that query.

Note that for the search query to work, you have to set your own key (of the module that you want to test) in config.py  

If you want a public endpoint, use the below button to deploy on Heroku and fill the relevant API keys that you would like to use:

[![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy)

### TL;DR for Beginners

1. J.A.R.V.I.S. runs on Python 2
1. For the search query to work, you have to set your own key (of the module that you want to test) in config.py
1. The best place to ask anything: https://gitter.im/swapagarwal/JARVIS-on-Messenger
1. Some issues are reserved for you! https://github.com/swapagarwal/JARVIS-on-Messenger/labels/Low-Hanging%20Fruit
1. If you're working on something, let everyone know by either creating an issue or commenting on an existing one so that work is not duplicated.
1. Prefer using an IDE (Use [PyCharm](https://www.jetbrains.com/pycharm/download/) if you don't have any preference yet)