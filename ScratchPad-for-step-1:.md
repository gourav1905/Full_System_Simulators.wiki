## Checks
1. The parameters for L3 like mshrs, hit latency and response latency
2. Check where l1i and l1d cache are initialized whether they are properly initialized
3. Where Dram allocation is happening
4. Didn't get a clue for implementing L3XBar() so initialized l3bus with L2XBar()

## Misc 
1. Non-Blocking Caches

# Findings
1. Since SE mode has no scheduler, it can't effectively implement threads or multiple workloads
   As it requires thread scheduler, or some kind of program scheduler

   > So, For multi-threading programs we need to implement them on FS mode +
   and I think this holds for the multiprogrammed environment as well
   http://gem5.org/Multiprogrammed_workloads
   > There is SMT mode in SE but in that we need to specify multiple workloads. No. of threads is equal to no. of workloads

