**Title:** State of the Bitcoin Network  
**Link:** http://hackingdistributed.com/2017/02/15/state-of-the-bitcoin-network/ | http://archive.is/bor9C  
**Author:** Adem Efe Gencer, Emin Gün Sirer  
**Date:** 2017/02/15

***

## TL;DR

The authors make empirical measurements of the Bitcoin P2P network's bandwidth capacity over time, and advocate for making engineering decisions (e.g. maximum block size) using objective metrics. Based on their measurements, the authors suggest that the Bitcoin block size could have been safely raised by at least 70% between 2016 and 2017, ignoring deployment concerns.

* Empirical measurements demonstrated:
  * a 70% increase in median provisioned bandwidth within the Bitcoin P2P network from 2016 to 2017
  * a median P2P latency of 110ms
  * the most successful miner during Q4&Q4 of 2016 had less than 20% of blocks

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

* Claim: Data about mining pool shares were collected by the authors over a year.
* Observation: Bitcoin miners can include arbitrary data in blocks they mine up to a certain length; this often includes text that ostensibly identifies the entity who mined the block, if not the entities who provided the hash power to mine the block.
* Claim: Bitcoin miners voluntarily provide the identity information in mined blocks consistently enough to uniquely identify miners and compare their share of mined blocks.
* Observation: Entities with hash power form pools to collectively mine blocks, and pools compete with one another to attract miners. Therefore, one measurement of the share of hash power in the network is to see which pool mines a block. Note that some pools appear to be formed solely by hardware owned by a single corporation, whereas other pools appear to consist of contributions from many individuals.
* Claim: The results of the authors' measurement "show that the weekly mining power of a single miner has never exceeded the 30% of the overall mining power in 2016," where a "mining power" is an entity with a consistent identifying flag in mined block data.
* Claim: The results of the authors' measure show that during Q3 and Q4 of 2016 "the highest mining power has consistently been under the 20% range."

## Conclusions

This study measured a series of metrics concerning resource capacity and consumption in the Bitcoin P2P network. Along the metrics measured, the authors found:
* There was a downward trend in the ratio of capacity over consumption, e.g. for median provisioned bandwidth.
* There was a downward trend in some metrics related to the notion of "mining centralization" during 2016.
* Based on the measurements gathered, an increase in the maximum requirements for running the Bitcoin software (such as maximum block size) is justifiable.

## Links to Discussion

* https://www.reddit.com/r/Bitcoin/comments/5u85ou/state_of_the_bitcoin_network_hacking_distributed/ http://archive.is/6i2Lm
  * Good question: "What I'd like to know is whether the change in the median bandwidth of the nodes is due to relative increase in the number of nodes provisioned in datacenters or a relative decrease due to attrition of non-datacenter nodes. Do the authors have a theory?"
  * [Response](https://twitter.com/el33th4xor/status/831935652409139204): "good question, we are looking at it. we have no conjecture as of now."
* The findings in this post were also presented in a talk entitled "Miniature World: Measuring and Replicating
Real-world Blockchain Deployments". [ [slides](https://cyber.stanford.edu/sites/default/files/efegencer.pdf) ] [ [video](https://www.youtube.com/watch?v=89Cujo_Czg4) ]

## Relevant Outside Observations & Phenomena

* [Nielsen's Law of Internet bandwidth](https://www.nngroup.com/articles/law-of-bandwidth/) states that: a high-end user's connection speed grows by 50% per year
* [Average U.S. Internet speed more than tripled from 2011 to 2016](http://bgr.com/2016/01/02/us-internet-speeds-average/)

## Criticisms

1. Median provisioned bandwidth measurements do not necessarily indicate how broadly the computers constrained by that bandwidth is controlled. In the extreme example, a small number of co-located, government-operated data centers could provide a high median provisioned bandwidth, but serve as a poor measurement to address security concerns about malicious behavior by those data centers. Additional metrics may be required to address these concerns.
2. Median provisioned bandwidth may not be the primarily bottleneck with respect to mining and transaction verification. Additional measurements of resource capacity and consumption such as CPU and memory may be required to address these concerns.
3. The data collection methodology and raw data collected were not open sourced, and have not been independently reproduced by other researchers to date.