
                                                               Welcome to the hasher wiki!

## How to Brute Force with Two Files
if you have a file with random password (that is raw) and you want to brute force it with a file that has bunch of hashes(MD5 is supported yet) you need just run this command:


`./hasher md5 -r raw.txt -h hash.txt`

```
-r --> stands for `raw`
-h --> stands for `hash`
```


![image](https://github.com/shareghzadeh/hasher/blob/master/images/pic-selected-230729-2020-47.png)

**NOTE:** Pay attention to using the exact argument and placing them in the right place otherwise it won't work

***
## How To Brute Force With a Single Text and a File
If you have a text or hash and you want to check them with your file, this is how you do it:

`./hasher md5 -d 123 hash.txt`

![imaage](https://github.com/shareghzadeh/hasher/blob/master/images/pic-selected-230729-2042-42.png)

**OR**


`./hasher md5 -d "202cb962ac59075b964b07152d234b70" raw.txt`

![img](https://github.com/shareghzadeh/hasher/blob/master/images/pic-selected-230729-2043-20.png)

- in the first command we have the raw text and we want to check it with our md5 hash file.
- in the second one we have the md5 hash and we want to check it with our raw text file.


***

## How To Create Hash File From a Raw Text File

if you have a text file and you want to have a hash of it you can use this command:

`./hasher md5 -e raw.txt -o hash.txt`

![img](https://github.com/shareghzadeh/hasher/blob/master/images/pic-selected-230729-2223-33.png)

- in this command we used `-o` flag and then specified new hash file name that we want to store out hashes

