Cache access takes 3 stages to handle. This is because the cache is designed using block ram modules to store the data. The cache is set by default to be 1024 entries deep, have the line size is adjustable via a parameter. The stages are:
1. Access I-cache
2. Capture cache output to register
3. Tag compare and send AXI request on miss

Since a cache miss will occur in the 3rd stage, a separate set of registers is needed to store the 1st and 2nd stage data while you wait. 