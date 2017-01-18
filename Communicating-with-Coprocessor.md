## Why do I need a co-processor?

Running vision processing code is expensive. It takes up a considerable amount of processing power of the RoboRIO. Some teams come up with ways to work around this problem: use a co-processor to do vision processing. Communicating with the co-processor is mainly done through network, either by network tables or by sending TCP/UDP packages. These methods, however, has been found to have noticeable lagging. 

