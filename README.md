# cricket_statistics

A simple bash script that allows someone to get statistics directly from cricbuzz about players, teams, and all time records.

## The Problem

I am a cricket fan and the website, Cricinfo, has many tables that are pretty difficult to access as well as slow with many entries. Whenever I have tried to access statistics, it is simply too slow to load. Thus, this tool will enable someone to load statistics directly into one's computer, locally saving some stats.

## How It Works

The following is the flowchart for the tool. The first thing that a user should do is to call "./cricket_info data". This will allow the cricbuzz API to pull cricket statistics from cricinfo, and put it in the local directory for other commands to use. If this command is not yet called, any other commands will show an error message. Afterwards, you may use "./cricket_info filter <filter1> <filter2> ..." to identify data that matches your filters. One may use "asc" or "dec" to show the bottom/top values of the data, as well as -n <number> to change how many entries are shown, default being 10.

![System diagram](<CS 193 Cricket Info Flowchart.drawio (1).png>)

## Tech Stack

- **Language:** Bash
- **External tools:** grep, curl, cricbuzz API.

## Setup

```bash
git clone https://github.com/whynoms/cricket_statistics.git
cd cricket_statistics
```

## Usage

```bash
./cricket_info arg1 arg2 arg3
```

## Roadmap

- [ ] Allow for multiple filters to be put in
- [ ] Real time statistics from current games

## Author

whynoms, [github](<https://github.com/whynoms>)
