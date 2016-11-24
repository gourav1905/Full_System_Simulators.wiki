# System Emulation

## Make the script for O3CPU

Check m5out/Config.ini by setting the appropriate flags.
Challenges :- 
* Set the branch predictor
* Set the l3 Cache
* If possible set the cores

* Check the programs to simulate
* Simulate some million instructions using --debug-help options
* Get the desired performance matrices in separate files
* What sort of pipelining is used ? is it architecture dependent or CPU dependent ?

* Compare the matrices

### Misc : 
* Look out for using Ruby for cache coherence protocols
* Something for M5Pthreads since we are using system call emulation
* What about Threads and cores ? Pipeline ? MultiProcessing ?

### Note :- 
* For help visit http://pages.cs.wisc.edu/~markhill/cs757/Spring2016/wiki/index.php?n=Main.Homework3
* For Trace Debugging http://www.gem5.org/Trace_Based_Debugging
