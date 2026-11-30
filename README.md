# Screen Time Session Recorder

Allows a user to create screen time sessions and compare how long they spent vs how long they wanted to spend

## The Problem

A problem I have is that sometimes I tell myself I can have a little break from what I'm doing to scroll. However, when I do this, I often end up scrolling much longer than I intend to.

## How It Works

- Allows user to choose between creating a new session, viewing sessions, remove a session, or exit the program
- Creating a session takes the user's desired session length, date, and how long they actually ended up spending on the screen
- Removing a session is based on the session number which the user can view if they view the sessions

![System diagram](docs/DesignDiagram.png)

## Tech Stack

- **Language:** Java
- **Libraries:** java.lang.IO

## Setup

Requires Java 25+

```bash
git clone https://github.com/npsanga/CS193-Final-Project.git
cd CS193-Final-Project
```
  
## Usage

```bash
cd src
javac *.java
java Main
```
Example run:
```bash
New Session [1]
View Sessions [2]
Remove Session [3]
Exit [4]
1
Enter session time in minutes:
20
Enter session date (String with no comma, any format):
November 20 2026
Enter actual session length in minutes:
24
New Session [1]
View Sessions [2]
Remove Session [3]
Exit [4]
2
=============================================
Session: 1
Desired Session Length: 20.0 minutes
Session Date: November 20 2026
Actual Session Length: 24.0 minutes
4.0 minutes over expected length :(
=============================================
New Session [1]
View Sessions [2]
Remove Session [3]
Exit [4]
3
Enter session number to remove:
1
Removed session 1
New Session [1]
View Sessions [2]
Remove Session [3]
Exit [4]
4
Thank you for using screen time session tracker :)
```

## Roadmap

- [ ] Make it runnable from a desktop file
- [ ] Compute weekly average difference, save to CSV every week
- [ ] Session removal (completed)

## Demo
https://www.youtube.com/watch?v=9Md34Ntv9rk

## Author

Nathan Sanga, https://github.com/npsanga/CS193-Final-Project/edit/main/README.md
