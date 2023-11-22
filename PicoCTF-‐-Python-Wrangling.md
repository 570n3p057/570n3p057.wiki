# PicoCTF Practice Writeup
**Python Wrangling - 10pt**

https://picoctf.org

_Author: syreal_

**Description**

"Python scripts are invoked kind of like programs in the Terminal... Can you run this Python script using this password to get the flag?"


***

 With this challenge there was not a ton of...well..challenge.  It seems to have been intended for beginners. 

There are three files with this challange, and all 3 are used.
* ende.py: is the code that is used to obtain the flag.
* pw.txt: is the password used when ende.py is executed.
* flag.txt.en: is the flag itself.

***

 It is great practice to review the code before it is executed. With review of ende.py it is importing sys and base64 libraries.  This should indicate at first glance there is a encoding/decoding of base64 text.  There is also a import of cryptography from Fernet library, further indicating there will be encryption/decryption of some sort. When looking up Fernet https://cryptography.io/en/latest/fernet/ it is found that this is a symmetric encryption.  If some are not aware symmetric encryption uses the same password to encrypt plain text into cipher text and decrypt cipher text back into plain text. 

    import sys
    import base64
    from cryptography.fernet import Fernet

The next portion of code is what will be displayed when the code is ran with out arguments, and when the -h flag is evoked.

    usage_msg = "Usage: "+ sys.argv[0] +" (-e/-d) [file]"
    help_msg = usage_msg + "\n" +\
        "Examples:\n" +\
        "  To decrypt a file named 'pole.txt', do: " +\
        "'$ python "+ sys.argv[0] +" -d pole.txt'\n" 

Help Output:

![ende_help](https://github.com/570n3p057/570n3p057/assets/151689046/843a8e95-ca61-47e3-8d19-50954ed6cd49)


Empty arguments output:

![ende_noargs](https://github.com/570n3p057/570n3p057/assets/151689046/cefc27a9-e339-4dff-8d79-e7bcf48892cb)

 The following section verifies if there are arguments provided when the script is executed.  If there are no arguments then the usage_msg above is printed and the script is exited.

    if len(sys.argv) < 2 or len(sys.argv) > 4:
        print(usage_msg)
        sys.exit(1)


 There are two switches -e and -d; these would indicate encode and decode respectively. Both request a password.  This would be the password from pw.txt. 

 The section of code that responds with the _-e_ switch indicates a password is needed.  This can be as part of the arguments passed to the script, or it can be requested at time of execution. The password is assigned to _sim_sala_bim_, then it is ran through base64 encoding and assigned to _ssb_b64_ variable.

 _ssb_b64_ is then encrypted using the Fernet symmetric encryption library and assigned to the variable _'c'_. The password must be 32 characters in length that are url-safe base64-ecoded bytes.  With the example, I will use '_a3sdD239acDs35dWkJisleixve3dsek9_', with out the quotes of coarse.

 The script then opens a file _'f'_ as binary type and read/write mode. The contents of _'f'_ is read and assigned to the variable _'data'_, then that is written to standard out _'stdout'_.

    if sys.argv[1] == "-e":
        if len(sys.argv) < 4:
            sim_sala_bim = input("Please enter the password:")
        else:
            sim_sala_bim = sys.argv[3]

        ssb_b64 = base64.b64encode(sim_sala_bim.encode())
        c = Fernet(ssb_b64)

        with open(sys.argv[2], "rb") as f:
            data = f.read()
            data_c = c.encrypt(data)
            sys.stdout.write(data_c.decode()

Encoding output:

![ende_encodeOutput](https://github.com/570n3p057/570n3p057/assets/151689046/5c1ae5c0-9eef-429e-95bd-d80633a0e279)


 This output can be saved to a file, or the bash/zbash output to file '>>' can be used to direct it to a specific file. Note, this will not display the prompt for the password.  I would suggest to add the password as a 3rd argument.

Bash directing output to file:

![ende_bashOutputFile](https://github.com/570n3p057/570n3p057/assets/151689046/93bfa770-2082-4be5-8bf7-0a3a2f7f67b9)

Contents of file:

![ende_bashOutputFile_tail](https://github.com/570n3p057/570n3p057/assets/151689046/262188fd-bb05-433f-8774-a36507e65d16)

 And now with the decoding...Again, the password used to encrypt the message must be used to decrypt the message.  Thankfully we are the one who set the password and recorded it. 

 The same command will be used to decrypt the message with the exception of using the _-d_ flag and encrypted file.

 The password is processed the same as the encryption portion of the script above.  The password is encoded to base64, then ran through Fernet symmetrical encryption.  This is where the simmilarity stops.

 The file is opened as read, the contents read and assigned to _'data'_, then decrypted and then output to the command line using _'stdout'_ from the system library. 

    elif sys.argv[1] == "-d":
        if len(sys.argv) < 4:
            sim_sala_bim = input("Please enter the password:")
        else:
            sim_sala_bim = sys.argv[3]

        ssb_b64 = base64.b64encode(sim_sala_bim.encode())
        c = Fernet(ssb_b64)

        with open(sys.argv[2], "r") as f:
            data = f.read()
            data_c = c.decrypt(data.encode())
            sys.stdout.buffer.write(data_c)

Decryption output:

![ende_decrypt](https://github.com/570n3p057/570n3p057/assets/151689046/35cb23e1-2571-4667-9362-8f40becf4c0e)

 Now that the code has been broken down, and understand how it functions, we can use the other files to complete this challenge and capture the flag! 

>[!NOTE]
>Side-note, when code is provided, it is best practice to examine prior to executing it. In this case it >was a simple review and easy to follow for breakdown.  When code is obfuscated, or compiled it becomes >more difficult to breakdown and posses more risk. Reverse engineering of applications is possible to an >extent, but that is for a later write-up.