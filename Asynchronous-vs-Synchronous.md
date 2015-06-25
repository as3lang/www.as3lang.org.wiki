Gentle Introduction
-------------------

When in programming you deal with **input** and **output** (eg. **I/O**) you fatally end up with the choice of how do you process the data ?

**Asynchronous** or **Non-Blocking** is a form of processing I/O in such a way that when you start to process one set of data you do not have to wait for this processing to end to deal with another set of data.

**Synchronous** or **Blocking** is a simpler form of processing I/O which when you start to access a set of data you have to wait for it to complete before accessing another set of data.


For example: moving 3 files from A to B

synchronous / blocking
```
move file1
wait ...
file1 moved

move file2
wait ...
file2 moved

move file3
wait ...
file3 moved
```

asynchronous / non-blocking
```
move file1
move file2
move file3

wait ...

file2 moved
file1 moved
file3 moved
```

Command-line Input/Output
-------------------------

On the command line you have access to standard streams:
  - Standard Input or **stdin**
  - Standard Output or **stdout**
  - Standard Error or **stderr**  
    (it's like a 2nd stdout reserved only for errors)




