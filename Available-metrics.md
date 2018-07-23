### 1. Number of total un-acknowledge messages in queues
This will be displayed in New Relic as a graph. A user can identify easily the variation of un-acknowlesge message count in queues. This will help to identify any network failures between the broker and consumers. And also this is an indication of consumer failures.

### 2. Number of total messages in queues
This will be a graph showing the variance of total messages in all queues with time. This includes all kind of messages (UnAck messages, Ready Messages, etc ) in each queue. 

### 3. Number of total redelivered messages in queues
This graph will show the variation of re-delivered message count in all queues. This is an indication of any network failure or consumer failure. 

### 4. Number of total unroutable messages
The messages which were not properly routed from exchanges to queues will be shown in a graph as a count. These messages returned to the publisher as unroutable by the broker. This is an indication to identify the messages with invalid tags. 

### 5. The message published in rate
This value is the rate of message publish, to the broker. This rate variation will be shown in a graph against to time.

### 6. Message deliver rate 
This graph will show the variation of message deliver rate from the brocker to consumers, against the time.

### 7. Memory usage as a percentage
memory usage of a node will show in graph as a percentage (used_memory devided by memory_limit), against to time.

### 8. Total memory usage in Mb
Total memory usage of the node will be shown in this graph (value will be in Mega bytes). 

### 9. Node status
Indication to identify weather the node is runnning or not. If node is healthy then the graph value will be 1 and otherwise it will be 0.

### 10. Max meessage publish rate for a period
This will be shown under summery metrics

### 11. Max meessage deliver rate for a period
This will be shown under summery metrics
