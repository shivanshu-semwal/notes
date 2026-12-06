# Textfu

## ASCII Art

- `lolcat`
    - used to insert rainbow like colors in the terminal
- `fortune`
    - print any random text message
- `cowsay`
    - asii art with thought bubble
- `figlet`
    - ascii art for text
    - clock: `while true; do date -u +"%H:%M:%S"| figlet -f mono12.tlf -w 1000; sleep 1; clear; done`
- `toilet`
    - `toilet --font pagga --filter gay text`
    - `toilet --font pagga --filter metal text`
    - `toilet --font pagga text`

### xargs

- better than `xargs` when running some commands for many files
- do `man xargs` for help

#### some uses

##### convert all files from one extension to another using some other tool

`ls -1 | sed -e 's/\.mkv//' | xargs -I _ ffmpeg -i _.mkv _.mp4`

- `ls -1` prints the files in a folder in one column
- `sed -e 's/\.mkv//'` remove the extension `.mkv` from the file name
- `xargs -I _ ffmpeg -i _.mkv _.mp4` converts the file to a `mp4` file voila!


### fold

Wrap the text to certain length

- `fold -w 66 -s file.tex`
