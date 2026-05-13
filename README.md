# funke

This tool aims at making everything easily searchable.
* Your local files and directories 
* Your Applications
* The Web

All with a single command. 


## Local search 

For searching local files a destinction is made 
between `files`, `directories` and `applications`. 
Each will be distinctly indexed and provides a distinct set of result fields.

A local SQLite database will be used as index storage. 
The initial indexing run may take a while. Subsequent runs only transverse
through changed files, minimizing overhead and speeding things up.

### Application search

Applications which are installed on your system, have a `.desctop` file laying 
in either `/usr/share/applications/` or `~/.local/share/applications/`, will be picked up and indexed.

### Files and directories 

All files and directories in your home directory will be 
traversed adn indexed. To exlude directories add them to 
`exclude_paths` in `config/config.json`. 


## Web search 

For providing web search results, the HTML from DuckDuckGo lite is fetched 
and parsed. This is : 

1. Free 
2. Fast 
3. Easy 
4. A little bit hacky
5. Not always reliable 

But in general it works.

What makes it unreliable? DuckDuckGo`s (fair and undertandable) anti-bot measures.
They can be tricked generally easy by fetching a few extra files.
But running to many queries in a short succession may trigger them and the results will return empty.

For the purposes of this project, however, which just wants to use them fairly for a unified search experience, 
this is acceptable.


## Installation

### Prerequisites

- Python 3.11+
- `curl-impersonate` (for web search)
```bash
  yay -S curl-impersonate
```
- `libmagic` (for file mime detection)
```bash
  sudo pacman -S file
```

### Install

```bash
git clone https://github.com/WilliBoelke/funke.git
cd funke
pip install -e . --break-system-packages
```


## Usage 

### Indexing

Run the initial index (this will take a few minutes on first run):

```bash
fk index
```

### Systemd Timer (optional)

To keep the index updated automatically:

```bash
mkdir -p ~/.config/systemd/user/
ln -s /path/to/funke/systemd/funke-indexer.service ~/.config/systemd/user/
ln -s /path/to/funke/systemd/funke-indexer.timer ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now funke-indexer.timer
```

### Configuration

Copy the default config:

```bash
mkdir -p ~/.config/funke
cp config/config.json ~/.config/funke/config.json
```

Edit `~/.config/funke/config.json` to set your preferences.


## What is this for? 

