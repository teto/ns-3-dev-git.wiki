I was asked by email how to reproduce the results in:

> Matthieu Coudron, Stefano Secci, An implementation of multipath TCP in ns3, Computer Networks, Volume 116, 7 April 2017, Pages 1-11, ISSN 1389-1286, http://doi.org/10.1016/j.comnet.2017.02.002.`
> `(http://www.sciencedirect.com/science/article/pii/S1389128617300403)

Contrary to my previous publications, the complexity of the setup makes it hard to provide an easy do-it-all scripts. Hopefully in the long run, as changes get upstreamed and software improve, the replication should become smoother.
Meanwhile here is a summary of steps you can follow to replicate the results.
Be prepared to patch things, suffer, cry, run, coming back, founding enlightement, realize you are wrong; you might be faster rewriting your own scripts

For both ns3 and DCE+linux, I generate pcaps so that I can use the same workflow to analyze results:

- To generate the plots, I used my own soft: https://github.com/teto/mptcpanalyzer/tree/new_plots (latest branch but not stable).

- I forked DCE to add a callback to start sending data https://github.com/teto/ns-3-dce/tree/mptcp_tests

- there are the scripts I used to automatically generate the graphics: https://github.com/teto/ns3-testing First you run ./test_ns3.py then ./boxplot.py to generate the graphics. You might want to set the environement variables NS3_FOLDER and DCE_FOLDER to where both are installed.


Note: if you are interested in MPTCP latencies, to distinguish between good and bad reinjections (similar to RTOs), you might want to have a look at this bugfix https://code.wireshark.org/review/#/c/18961/