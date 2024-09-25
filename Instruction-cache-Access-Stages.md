Cache access takes 3 stages to handle. This is because the cache is designed using block ram modules to store the data. The cache is set by default to be 1024 entries deep, have the line size is adjustable via a parameter. The stages are:
1. Access I-cache
2. Capture cache output to register
3. Tag compare and send request on a cache miss.

When a cache miss occurs, the outputs of stage 1 will be stored in a temporary register, as when the new line is placed into the cache, it will overwrite the stalled line. As a result, the miss process looks like:
1. Miss occurs, back up I-cache output, stall the rest.
2. Wait for fetched line
3. Fetched line received and inputted into cache, also forwarded to tag comparer/pre-output register
4. Backed up line from 2nd stage placed into register used for comparing, works normally
There is a minimum of 4 cycles of stalling on a miss (but probably more depending on handshake)

This module is meant to connect directly to a memory arbiter to handle addressing and sending axi4 requests to IP cores.