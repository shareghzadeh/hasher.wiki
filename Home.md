Welcome to the **hasher** wiki!
## How to Brute Force with Two Files
if you have a file with random password (that is raw) and you want to brute force it with a file that has bunch of hashes(MD5 is supported yet) you need just run this command:


`./hasher md5 -r raw.txt -h hash.txt`

```
-r --> stands for `raw`
-h --> stands for `hash`
```


![image](https://github.com/shareghzadeh/hasher/blob/master/images/pic-selected-230729-2020-47.png)

**NOTE:** Pay attention to using the exact argument and placing them in the right place otherwise it won't work