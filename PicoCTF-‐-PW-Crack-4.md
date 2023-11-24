# PicoCTF Practice Writeup

## PW Crack 4 - 100pt

https://picoctf.org/

Author: LT 'syreal' Jones

**Description**
Can you crack the password to get the flag? Download the password checker _level4.py_ and you'll need the encrypted _flag.txt.enc_ and the _level4.hash.bin_ in the same directory too. There are 100 potential passwords with only 1 being correct. You can find these by examining the password checker script.


***

There are 3 required files for this challenge:
* level4.py
* flag.txt.enc
* level4.hash.bin

***

First thing first, review of the file _level4.py_:
Above the line of '#' should not be altered as it is not help to find the flag.
Moving on there are two lines that open the other two files _flag.txt.enc_ and _level4.hash.bin_.

```
flag_enc = open('level4.flag.txt.enc', 'rb').read()
correct_pw_hash = open('level4.hash.bin', 'rb').read()
```
Function _"level_4_pw_check"_ is the main function and called when the script is executed by _"level_4_pw_check()"_.  This function requests the user input and assigns it to _"user_pw"_, then calls out to function _"hash_pw"_ with its output assigned to _"user_pw_hash"_.  It then uses the _if_ condition checking _"user_pw_hash"_ matches _"correct_pw_hash"_.  If it matches it decrypts and prints the flag, if it does not it displays _That password is incorrect_.  

```
def level_4_pw_check():
    user_pw = input("Please enter correct password for flag: ")
    user_pw_hash = hash_pw(user_pw)
    
    if( user_pw_hash == correct_pw_hash ):
        print("Welcome back... your flag, user:")
        decryption = str_xor(flag_enc.decode(), user_pw)
        print(decryption)
        return
    print("That password is incorrect")

```

The following processes the user input through a MD5 hash algorithm and returns it back to _"level_4_pw_check"_:
```
def hash_pw(pw_str):
    pw_bytes = bytearray()
    pw_bytes.extend(pw_str.encode())
    m = hashlib.md5()
    m.update(pw_bytes)
    return m.digest()
``` 

Now for the interesting part:
```
# The strings below are 100 possibilities for the correct password. 
#   (Only 1 is correct)
pos_pw_list = ["158f", "1655", "d21e", "4966", "ed69", "1010", "dded", "844c", "40ab", "a948", "156c", "ab7f", "4a5f", "e38c", "ba12", "f7fd", "d780", "4f4d", "5ba1", "96c5", "55b9", "8a67", "d32b", "aa7a", "514b", "e4e1", "1230", "cd19", "d6dd", "b01f", "fd2f", "7587", "86c2", "d7b8", "55a2", "b77c", "7ffe", "4420", "e0ee", "d8fb", "d748", "b0fe", "2a37", "a638", "52db", "51b7", "5526", "40ed", "5356", "6ad4", "2ddd", "177d", "84ae", "cf88", "97a3", "17ad", "7124", "eff2", "e373", "c974", "7689", "b8b2", "e899", "d042", "47d9", "cca9", "ab2a", "de77", "4654", "9ecb", "ab6e", "bb8e", "b76b", "d661", "63f8", "7095", "567e", "b837", "2b80", "ad4f", "c514", "ffa4", "fc37", "7254", "b48b", "d38b", "a02b", "ec6c", "eacc", "8b70", "b03e", "1b36", "81ff", "77e4", "dbe6", "59d9", "fd6a", "5653", "8b95", "d0e5"]
```
The above provides the correct password...its a matter of which one is the correct one. One could brute force it by manual entry...but who would want to enter each one, one at a time?  So lets alter our provided code and add this towards the top of the file.

We need to then make a few changes to the renaming code:
1) the initial call:
` level_4_pw_check(pos_pw_list) `
and
`def level_4_pw_check(pos_pw_list)'
as well as adding the following at the top of the _"level_4_pw_check"_ function:
```
for i in pos_pw_list:
        user_pw = i
        user_pw_hash = hash_pw(user_pw)
```
This for loop will check through each of the entries in _"pos_pw_list"_ in automated fashion...removing the need to manually enter each and every option.

```
$python3 level4.py 
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
That password is incorrect
Welcome back... your flag, user:
picoCTF{redacted}
```
