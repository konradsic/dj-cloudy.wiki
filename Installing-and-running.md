# Installing
To install the bot you should install Python first. You should also install all other dependencies that are listed in `requirements.txt`. A list of them is shown below

| # | Name            | Used version* | Description / What is it for | Required |
|---|-------------|---------------|------------|----------|
|1. | discord  | 2.0.0 | Discord API handler - need it to work | ✅ |
|2. | wavelink | 1.3.3 | Lavalink server requests + music | ✅ |
|3. | pyfiglet | 0.8.post1 | Showing fancy figlet at beginning | ✅ | 
|4. | asyncio  | 3.4.3 | Asynchronous tasks, starting nodes etc. | ✅
|5. | urllib3 | 1.26.12 | discord.py's dependency for discord API reuqests | ✅ |
|6. | click | 8.1.3 | Terminal argument parsing | ❌ |
|7. | colorama | 0.4.6 | Fancy colorful in-terminal text | ✅ |  
|8. | requests | 2.28.1 | Requesting data from HTTP(s) pages | ✅ |
|9. | lyricsgenius | 3.0.1 | For lyrics functionality |  ✅ / ❌ |

*: Used version means on what version of the package the bot was tested. You should use it, other version may cause bot to unexceptedly crash

### Step one: install Python
To install Python go to https://www.python.org/downloads/release/python-3913/ and find the "Dowloads" section. Then download the file compatible with your system and install Python. The bot should work on Python >= 3.7 but it is not guaranteed.

### Step two: clone the repository
> To clone this repository you need to install git first, but I am not going to explain everything like that here

To clone the repository locally run
```sh
git clone https://github.com/konradsic/dj-cloudy
```
It should download all files from this repository now. You should change directory to the bot's now
```cmd
cd dj-cloudy
```

Congrats! You can go to the next step now

### Step three (optional) setup Python virtual environment
To do that run
* On Windows, Linux or MacOS change directory to the bot's first (skip if already done) 
```cmd
cd dj-cloudy
```
* Then activate the virtual environment
```cmd
python3 -m venv .venv 
".\.venv\Scripts\activate"
```

### Step four: install the dependencies
To do that run
```sh
python3 -m pip install -r requirements.txt
``` 
Great! Now you can run the app (Read the "Running the bot" section)

# Running the bot
> If you didn't do that yet go to the "Installing" section

To run the bot you need to do the following:
* Copy `data/config.json` file content and create a new file in the *data* folder: `bot-config.json`. Paste the contents there and replace necessary values with tokens and other stuff.
* Run the bot using `python3 main.py`. Make sure all dependencies are installed - otherwise the bot won't work. Some info will show and the bot should go online