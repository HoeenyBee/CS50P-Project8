## Description
This is my 8th Python project from the CS50P course. The program prompts the user for the name of a file and then outputs that file’s media type if the file’s name ends, case-insensitively, in any of these suffixes:
`.gif`
`.jpg`
`.jpeg`
`.png`
`.pdf`
`.txt`
`.zip`
If the file’s name ends with some other suffix or has no suffix at all, output `application/octet-stream` instead, which is a common default.

## Learning Outcomes
- Practiced using conditionals (`if`, `elif`, `else`) and logical operators (`or`)

## Usage
1. Clone or download the repository to your computer.
2. Open a terminal and navigate to the folder containing `extensions.py`. For example:
```bash
cd name-of-repo-folder
python extensions.py