The attention system refers to a conceptual system inside a NARS implementation, which manages the distribution of compute (CPU time, memory) resources.

An attention system should distribute the resources in an as fair as possible way. This relates to (bounded) rationality, too.

# Known implementations
## OpenNARS for applications
* very good attention system
* algorithm: based on ALANN2018, which used priority queues to rank tasks
## ALANN2018
* very good attention system
* algorithm: used priority queues to rank tasks
## OpenNARS for research
* was invented by Pei Wang
* uses a tuple of (priority,duration,quality)
