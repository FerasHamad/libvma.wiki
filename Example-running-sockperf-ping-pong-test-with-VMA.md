#### 1. Run sockperf server on Host A:  
`LD_PRELOAD=libvma.so sockperf sr`
#### 2. Run sockperf client on Host B:  
`LD_PRELOAD=libvma.so sockperf pp –i 1.1.1.12`

#### 3. Client expected output:  
`$LD_PRELOAD=libvma.so sockperf pp -i 1.1.1.12`  
` VMA INFO   : ---------------------------------------------------------------------------`  
` VMA INFO   : VMA_VERSION: 6.8.2-0 Release built on 2013-12-11-16:20:19`  
` VMA INFO   : Cmd Line: sockperf pp -i 1.1.1.12`  
` VMA INFO   : Log Level                      3                          [VMA_TRACELEVEL]`  
` VMA INFO   : ---------------------------------------------------------------------------`  
`sockperf: == version #2.5.231 ==`  
`sockperf[CLIENT] send on:sockperf: using recvfrom() to block on socket(s)`  
`[ 0] IP = 2.2.2.15        PORT = 11111 # UDP`  
`sockperf: Warmup stage (sending a few dummy messages)...`  
`sockperf: Starting test...`  
`sockperf: Test end (interrupted by timer)`  
`sockperf: Test ended`  
`sockperf: [Total Run] RunTime=5.100 sec; SentMessages=2240397; ReceivedMessages=2240396`  
`sockperf: ========= Printing statistics for Server No: 0`  
`sockperf: [Valid Duration] RunTime=4.988 sec; SentMessages=2218152; ReceivedMessages=2218152`  
`sockperf: ====> avg-lat=  1.108 (std-dev=0.244)`  
`sockperf: # dropped messages = 0; # duplicated messages = 0; # out-of-order messages = 0`  
`sockperf: Summary: Latency is 1.108 usec`  
`sockperf: Total 2218152 observations; each percentile contains 22181.52 observations`  
`sockperf: ---> <MAX> observation =   19.023`  
`sockperf: ---> percentile  99.99 =    6.347`  
`sockperf: ---> percentile  99.90 =    3.559`  
`sockperf: ---> percentile  99.50 =    2.302`  
`sockperf: ---> percentile  99.00 =    2.071`  
`sockperf: ---> percentile  95.00 =    1.539`  
`sockperf: ---> percentile  90.00 =    1.150`  
`sockperf: ---> percentile  75.00 =    1.085`  
`sockperf: ---> percentile  50.00 =    1.050`  
`sockperf: ---> percentile  25.00 =    1.022`  
`sockperf: ---> <MIN> observation =    0.979`  

#### 4. Analyze the client output:
**Average latency: 1.108 usec**