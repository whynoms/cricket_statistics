# cricket_statistics

A simple bash script that allows someone to get statistics directly from cricbuzz about players and all time records.

## The Problem

I am a cricket fan and the website, Cricinfo, has many tables that are pretty difficult to access as well as slow with many entries. Whenever I have tried to access statistics, it is simply too slow to load. Thus, this tool will enable someone to load statistics directly into one's computer, locally saving some stats.

## How It Works

The following is the flowchart for the tool. The first thing that a user should do is to call "./cricket_info data". This will allow the cricbuzz API to pull cricket statistics from cricinfo, and put it in the local directory, in the data/ folder for other commands to use. If this command is not yet called, any other commands will show an error message. Afterwards, you may use "./cricket_info filter <filter1> <filter2> ..." to identify data that matches your filters. One may use -n <number> to change how many entries are shown, default being 10.

Multiple filters may be useful to the user, these include: Record type, game type, year, team, and opponent. Use the -help command to get a further knowledge of the range of these.

NOTE: One must install jq to filter the data locally with bash. The intended usage of the script is meant to be on Linux native computers, as well as MacOS. Windows is harder, as you must change the location of where bash is, and install jq a different way.
- Ubuntu/Debian: ``sudo apt install jq``
- MacOS: ``brew install jq``
- Windows: [here's an article about it](<https://bobbyhadz.com/blog/install-and-use-jq-on-windows>)

![System diagram](<CS_193_Final_Project_Diagram.drawio.png>)

## Tech Stack

- **Language:** Bash
- **External tools:** grep, curl, cricbuzz API through crawlora, jq (must install)
- **Data Format:** data is saved in JSON files after obtained via an API

## Setup

```bash
git clone https://github.com/whynoms/cricket_statistics.git
cd cricket_statistics
sudo apt install jq
```

## Usage

```bash
./cricket_info arg1 arg2 arg3
```
More information is available through running
```bash
./cricket_info -help
```
Example input (assuming local data has already been obtained):
```bash
./cricket_info filter mostRuns
Sachin Tendulkar
Virat Kohli
Kumar Sangakkara
Ricky Ponting
Sanath Jayasuriya
Mahela Jayawardene
Rohit Sharma
Inzamam-ul-Haq
Jacques Kallis
Sourav Ganguly
```

## Roadmap

- [X] Create -help command
- [X] Use Crawlora API with a decidated key to download data locally
- [X] Filter by one statistic (runs, wickets, wins)
- [X] Number of entries requested
- [X] Allow for multiple filters to be put in
- [ ] Real time statistics from current games

## Author

whynoms, [github](<https://github.com/whynoms>)

## Demo

[youtube](<https://youtu.be/HsmcKf9_xiw>)
