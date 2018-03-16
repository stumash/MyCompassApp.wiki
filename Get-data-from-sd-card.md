# TL;DR
Use the command
```
adb pull /storage/emulated/0/PATH/TO/FILE /LOCAL/PATH/TO/COPY/FILE
```
to copy files from the android's sd card to the computer that you connected it to via USB.

# Why you need the command
Our application, MyCompassApp, has a default directory to which it reads and writes files.  This directory can be accessed in java code via the incredibly explicit
```java
File defaultDir = Environment.getFilesDir();
```
The absolute path of the directory returned by the above function call is `/data/data/com.example.rogergirgis.mycompassapp`

We figured we could use the `adb` command-line utility to view the files we were saving to the above directory.
The `adb` utility is a program that you can run on a computer that gives you shell access to the android device you connect the computer to.

Unfortunately, when we tried to use `cd` and `ls` to view the files in the aforementioned directory, we got the
famous `permission denied` error.  It turns out that the directory is owned _by the application_ itself and the user running the `adb` utility cannot actually view the contents of that directory.

So, we opted to save the files to an SD Card instead, hoping that `adb` *could* read the files on the SD Card.
This can be achieved in java code using
```java
File sdCarDir = Environment.getExternalStorageDirectory().getAbsolutePath();
```

When our code writes to the sd card instead of to the default directory, it will write to a directory in the android file system called `/storage/emulated/0/`.  So we can use the following command to copy files fromt that
directory to the computer you are developing on.

```
adb pull /storage/emulated/0/PATH/TO/FILE /LOCAL/PATH/TO/COPY/FILE
```

And voila, many hours of work become a single command, as usual.