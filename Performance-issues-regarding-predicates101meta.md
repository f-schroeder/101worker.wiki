# The Problem

predicates101meta is taking a very long time, even for single contributions. This is problematic, since the new contribution process will require fast response times. Additionally, the performance will get worse, once predicates101meta is iterating over the complete 101repo directory.

Even though a lot of code is shared between the three modules [matches101meta](https://github.com/101companies/101worker/tree/master/modules/matches101meta), [predicates101meta](https://github.com/101companies/101worker/tree/master/modules/predicates101meta) and [fragments101meta](https://github.com/101companies/101worker/tree/master/modules/fragments101meta) predicates101meta is by far the slowest module of the three. The shared code is stored in a library called [matches101](https://github.com/101companies/101worker/blob/master/libraries/101meta/matches101.py).

The current discussion mainly focuses on two ways of making predicates101meta faster

# Changes in predicates phase of 101companies

Data gathered by @ar7u9o indicates that most of the time is spent with [code used for executing predicates](https://github.com/101companies/101worker/blob/master/libraries/101meta/matches101.py#L122-L145). This is consistent with the perceived performance of matches101meta and fragments101meta, since these two will never execute any code concerning predicates. 
![time geaendert](https://f.cloud.github.com/assets/1643263/391477/554771dc-a766-11e2-86a0-de8729d69af0.png)

The problem is most likely the sheer mass of rules and files that these rules are applied to. During a run, there are over 60000 predicate executions.

## Module based execution

### General idea
The predicate rules could be retired, at least for certain tasks that have lots of rules. Examples are _import matching_ or _matching of tokens_. They could be replaced by specialized modules, that store necessary rules or mappings with them. 
That way, more specific optimizations could be possible. It would also be possible to test all rules in one step (so that every file just needs to be looked at once). Another important advantage is that there is only one process involved. The current way produces lots of processes, since every predicate execution needs a own process.

### Results

none so far

## Grouping of rules

### General idea
All predicate rules that involve the same predicate, just with different arguments, could be grouped. The predicate would then need to take or create a mapping so that a file will just be looked at once. The predicate can then return a bitmask, indicating which rule succeeded or failed.

### Results

none so far

# Optimizing IO through a ram disk

## General idea
Basically, the idea is that predicate execution needs this long because of the mass of IO operations necessary. 60000 predicate executions means that there are 60000 files that need to be read from the HDD and processed (for example [extractor files](http://data.101companies.org/resources/contributions/antlrLexer/src/test/java/org/softlang/tests/Total.java.extractor.json), used for checking imports). 
Therefore, optimizing the speed whith which data is read can improve performance.

An easy way to do this is a ram disk. It will behave like a normal disk and store 101worker, 101results and 101web. This works, since 101worker uses only relative file paths.
It would be necessary to create a new module that copies the results into the persistent storage after the production cycle is finished, since data stored in ram disks will be gone once the server machine is restarted. 

## Results

### First results

__These results were created before fixing several predicates. The Exceptions that were thrown slowed things down considerably. Also, this might be the reason why there is so little difference between reading from an HDD and an Ramdisk.__

First results are discouraging. For creating the ram disks, the article on [ubuntuusers.de](http://wiki.ubuntuusers.de/RAM-Disk_erstellen) (german website) was used. The machine used for testing contained 4GB of RAM.
Commands to create the ram disks were:

* tmpfs: `sudo mount -t tmpfs none /mnt/ramdisk`
* ramfs: `sudo mount -t ramfs ramfs /mnt/ramdisk`

For profiling, Python provided cProfile. The call to the python script was `python -m cProfile program.py > predicates101meta.profile`.

The results are shown in this chart:
![perf_ram_normal geaendert](https://f.cloud.github.com/assets/1643263/391734/77437b90-a76c-11e2-901a-4b5173ab0745.png)

After the first test with tmpfs, I rebooted my machine and tried it again. Then I switched to ramfs (after a reboot), since tmpfs can put data in the /swap partition, if the ramdisk allocates more than 50% of the RAM. 

Raw output data can be found here:
* [HDD](http://pastebin.com/1iW705DV)
* [tmpfs 1](http://pastebin.com/SUC8vyqY)
* [tmpfs 2](http://pastebin.com/PdVB5h81)  
* [rmfs](http://pastebin.com/jk0XC3DF)


The data suggests one of two things - either I made __a mistake when gathering the data__ (in the sense that no ramdisk was used, but instead the normal HDD) or the __performance is not limited by IO operations__. 



# Multithreading matches101.py

## General idea

Since things are done one file at a time, it should be faster to try to check multiple files at the same time. So, a ThreadPool might be an option.

## First results

For the ThreadPool, a sample on [StackOverflow](http://stackoverflow.com/questions/3033952/python-thread-pool-similar-to-the-multiprocessing-pool) was used. Changes in matches101 looked like this:

```python
    pool = ThreadPool(5)

    print "Matching 101meta metadata on 101repo (phase \"" + str(phase)+ "\")."
    for root, dirs, files in os.walk(os.path.join(const101.sRoot, "contributions")):
        if not root.startswith(os.path.join(const101.sRoot, ".git")+os.sep):
            for basename in files:
                noFiles += 1
                if not basename in [".gitignore"]:
                    dirname = root[len(const101.sRoot)+1:]
                    pool.add_task(handleFile, phase, dirname, basename, suffix)
                    #handleFile(phase, dirname, basename, suffix)
    sys.stdout.write('\n')

    pool.wait_completion()
```

Results are summarized in the following chart:
![perf_multithreaded geaendert](https://f.cloud.github.com/assets/1643263/405356/584ace34-a9d1-11e2-9c9b-b59850e56a52.png)