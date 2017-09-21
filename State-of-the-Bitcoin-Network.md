**Title:** State of the Bitcoin Network  
**Link:** http://hackingdistributed.com/2017/02/15/state-of-the-bitcoin-network/ http://archive.is/bor9C  
**Author:** Adem Efe Gencer, Emin Gün Sirer  
**Date:** 2017/02/15

***

## TL;DR

* Empirical measurements demonstrated:
  * a 70% increase in median provisioned bandwidth within the Bitcoin P2P network from 2016 to 2017
  * a median P2P latency of 110ms

## Intro

* Observation: A sample of Bitcoin P2P peers which have relevant open ports indicates about 5,743 such nodes on January 9, 2017.

![Node distribution](http://hackingdistributed.com/images/2017-bitcoin/node-distribution.png)

* Claim: Adem and Emin have collected data about the Bitcoin network over time using a global network of machines spanning 5 continents.

## Provisioned Bandwidth

* Definition: **Provisioned bandwidth** is a lower bound on the estimated transmission bandwidth of a Bitcoin node.
* Claim: Provisioned bandwidth typically corresponds to the limits imposed by its last-mile connection to the Internet.
* Claim: Provisioned bandwidth forms the bottleneck for a bitcoin peer to receive/transmit blocks, transactions, and corresponding metadata.
* Observation: Higher provisioned bandwidth lets miners propagate/collect blocks to/from the network faster.
* Claim: Adem and Emin measured provisioned bandwidth as follows:
  * Request a large number of [full](https://twitter.com/el33th4xor/status/831932608900526080) (uncompressed) blocks from each Bitcoin P2P peer
  * Divide the time into epochs 
  * For each epoch, measuring the bandwidth either until all requested data is received or a predefined timeout is reached.

![Estimated provisioned bandwidth](http://hackingdistributed.com/images/2017-bitcoin/ipv4MaxEpochBw.png)

* Claim: The following patterns were observed for provisioned bandwidth, as shown in the above chart:
  * Large numbers of nodes had approx. 10 Mbit/s lower bound bandwidth capacity -- probably residential connections
  * Large numbers of nodes had approx. 100 MBit/s lower bound bandwidth capacity -- probably Amazon EC2 instances
  * Most nodes had approx. 5 MBit/s lower bound bandwidth capacity
  * Only about 10% of the nodes have a capacity under 5 Mbit/s
  * The median is over 50 Mbit/s
  * A small number of nodes had around 300 MBit/s lower bound bandwidth capacity

![Median provisioned bandwidth 2016 to 2017](http://hackingdistributed.com/images/2017-bitcoin/provisioned-2016-2017.png)

* Claim: Median provisioned bandwidth increased substantially between 2016 and 2017 by 70% from 33 Mbit/s to 56 Mbit/s
* Observation: Potential sources of error in the measurements include:
  * Possibility that the bottleneck on the path lies on the side of the measurement apparatus, and not the measured nodes
  * Possibility that other traffic near the measurement apparatus interferes with the measurements to make #1 true during a measurement
  * Possibility that the measured nodes shape traffic in a way that is specific to the measurement apparatus (e.g. throttle it)
* Claim: The 3 sources of error are unlikely, because:
  * "We have taken great pains to ensure that #1 and #2 errors are minimized."
  * "#3 is unlikely given what we know about the predominant client software and nodes' operational procedures."
  * "Conditions are sufficiently similar between last year's measurements and this year's such that measurement errors, to the extent they exist, would tend to cancel each other out."
* Observation: Assuming "decentralization" was sufficient in 2016 and that costs scale linearly with block size, a 70% increase in bandwidth capacity suggests that blocks could increase 70% in size safely.
  * Comment: Some costs to nodes and miners do not scale linearly, such as quadratic hashing of transaction inputs.
* Observation: This study measured the entire P2P network, but it's possible that the capacity of miners did not increase the same way as the rest of the network between 2016 and 2017.
* Observation: Provisioned bandwidth is only one of several possible metrics that could help to determine "safe" block sizes while maintaining other status quos.
  * Comment: [Bandwidth and latency are the two critical metrics that affect speed.](https://twitter.com/el33th4xor/status/831891381358518272) [Typically, latency is limited by geographic location and speed of light, but the pipes grow every year in bandwidth.](https://twitter.com/el33th4xor/status/831891882850390017)
* Observation: Miners could have provisioned bandwidth atypical of the rest of the network; the authors of the study challenge other researchers to study this empirically.
* Observation: We must consider variables outside of provisioned bandwidth when determining how different blocks impact resource utilization for actors in the P2P network.

## P2P Latency

* Claim: The researchers used their measurement network to measure latency between their nodes and other nodes in the P2P network, using triangle inequality to estimate upper and lower bounds of latency between peers that do not belong to them.
* Claim: Median latency between peers over IPv4 was 110ms in a network of 5.2 million P2P links
* Comment: No data was published for median latency of IPv6 or Tor peers, which were 16% and 3% of observed peers respectively.

![Pairwise Minimum Network Ping Times](http://hackingdistributed.com/images/2017-bitcoin/ipv4NwPing.png)

## Stale Peers

* Definition: A stale peer is one that is more than 1% behind in downloading blocks on the best chain.
* Claim: During the observation period, 2.6% of IPv4 peers, 1% of IPv6 peers, and 0% of Tor peers were stale
* Observation: The majority of stale peers exhibited behavior consistent with being indefinitely stuck due to software error rather than lack of provisioned bandwidth.

## Distribution of Mining Power

TODO

## Conclusions

TODO

## Links to Discussion

* https://www.reddit.com/r/Bitcoin/comments/5u85ou/state_of_the_bitcoin_network_hacking_distributed/ http://archive.is/6i2Lm
  * Good question: "What I'd like to know is whether the change in the median bandwidth of the nodes is due to relative increase in the number of nodes provisioned in datacenters or a relative decrease due to attrition of non-datacenter nodes. Do the authors have a theory?"
  * [Response](https://twitter.com/el33th4xor/status/831935652409139204): "good question, we are looking at it. we have no conjecture as of now."

## Relevant Outside Observations & Phenomena

* [Nielsen's Law of Internet bandwidth](https://www.nngroup.com/articles/law-of-bandwidth/) states that: a high-end user's connection speed grows by 50% per year
* [Average U.S. Internet speed more than tripled from 2011 to 2016](http://bgr.com/2016/01/02/us-internet-speeds-average/)

## Criticisms

TODO