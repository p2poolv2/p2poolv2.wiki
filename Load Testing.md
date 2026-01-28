To be ready for the 256Foundation's Telehash event, we needed to load
test our pool to be able to handle up to 4000 simultaneous clients
submitting shares. The goal was to find bottlenecks that needed
optimisation before Telehash. Mujina's support for cpu mining helped
us deliver a way to load test without spending money on compute. This
page describes the setup we used.

Running our load test we did find a couple of interesting bottlenecks
that we were able to optimise. We were then able to run load tests to
be sure the optimisations worked. So how did we run a load test for
our pool without spending money to buy a bunch of hashrate?

## Quick Backstory - JMeter

We have done some initial load testing using jmeter. See here:
https://github.com/p2poolv2/p2poolv2/tree/main/load-tests/jmeter-testing

We were able to fake bitcoind into sending the same blocktemplate to
the pool. Then we used jmeter to connect to pool, subscribe, authorise
and submit the same share, over and over again, at faster and faster
rates.

Using jmeter we were able to test connection handling and share
processing. However, we were missing testing the part of the code path
where we handle duplicate detection and other such niggly details that
could potentially be bottlenecks.

## Enter Mujina - The Badger

During conversation with Ryan, the lead dev on Mujina, we came up with
a better plan.

We identified two hacks that will let us spawn multiple Mujina cpu
miners on a single CPU and connect to the pool submitting shares. This
made it easier to load test the pool. We ended up realising that a
humble laptop with AMD Ryzen 7 can run up to 1000 Mujina CPU
miners. To reach 4000 miners working on a pool we needed four
machines.

The two hacks we used were:

1. On the pool end - We added a development only config option for the
   pool to `ignore_difficulty`. So the pool sent set_difficulty, the
   cpu miner ignored it and sent shares with difficulties less than 1.
   The pool again ignored the difficulty check for the share and
   validated it, saved it, etc as normal.
   
2. On Mujina's end - The Mujina cpu miner needed some tweaks to make
   this all possible. First it ignored the difficult sent by the pool,
   then it estimated what difficulty it needs to mine at to generate N
   shares per minute. We set this target to about 18 shares per
   minute, aiming for a share every three seconds. Finally, Mujina
   mined at this computed difficulty and sent shares to the pool, even
   if they were shares with difficulty between 0 and 1.
   
With the tweaks to Mujina, we then ran a thousand cpu miners on local
development machine and ran the pool to detect bottlenecks.

We used a lower end machine for this testing to artificially hit
scalability limits earlier than on a production server.

Mujina's wiki has details on how to run the cpu
miner. https://github.com/256foundation/mujina/blob/main/docs/cpu-mining.md

We used scripts like this

```bash filename: run-mujina.sh
#!/bin/sh

username=$1
worker_nr=$2

export MUJINA_USB_DISABLE=1
export MUJINA_CPUMINER_THREADS=1
export MUJINA_CPUMINER_DUTY=1
export MUJINA_POOL_URL=stratum+tcp://<pool.ip.add.ress>:3333
export MUJINA_POOL_USER=$1.w$worker_nr
export MUJINA_POOL_FORCED_RATE=18
echo "Starting $1.$2"
./target/release/mujina-minerd
```

Then ran the above script as follows. You will need GNU parallel.

```bash
seq 100 | parallel -j100 --delay 0.01 --results logs ./run-mujina.sh <mujina> {}
```

Just make sure your pool ignores the difficulty of incoming shares.

Big thanks to @rkuester for building Mujina and making the cpu miner
work so smoothly.
