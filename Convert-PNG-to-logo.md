# Preparing a logo for reading by jsonnet
_motivation is to have some sort of graphic on the front page of the companies house submission_
## Linux: Using imagemagik
Install the toolkit
```
sudo apt install imagemagick
```

```
convert my_logo.png PNG:- | base64 | tr -d "\r\n" | awk '{print "\"data:image/png;base64,"$1"\""}'> real_world\logo.jsonnet
```
_replace my_logo.png with your file_\
Assumes your data is in a sub-directory called 'real-world'

# Notes
The image can have an alpha channel (see through)
