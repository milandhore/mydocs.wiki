


An Introduction to MQSeries Messaging and Queuing
 
What is MQSeries?


A middleware product that implements a messaging and queuing framework.


Middleware - an intermediate software component that bridges dissimilar computing environments.


Messaging - programs communicate by sending data in messages rather than by calling each other directly.


Queuing - messages are put on queues in storage, eliminating the need for programs to be logically connected.



A messaging and queuing framework is inherently ASYNCHRONOUS!
 
 
A Brief History of MQSeries



1992 - Systems Strategies (SSI) develops ezBridge, a messaging and queuing product for VMS, Tandem, and Unix.


1992 - IBM announces Networking Blueprint defining three standard APIs for program to program communication:

 
•	CPI-C
•	RPC
•	MQI
 


1992-3 - State Street Bank (Boston) evaluates IBM messaging product (code name “Victory”)  for IBM CICS/ESA and SSI’s ezBridge on VMS and Tandem.


	“State Street Bank would like to announce the wedding of
IBM and Systems Strategies!”



1993 - IBM buys intellectual property rights for ezBridge from SSI

 
 
The Bride’s Wedding Preparation
(what SSI had to do)



•	Implement IBM Channel Protocol over TCP/IP and LU6.2 (more about channels later).


•	Implement the MQI interface functions (MQCONN, MQOPEN, MQPUT, MQGET, MQCOMMIT, MQCLOSE, MQDISC).


•	Implement MQI Error Semantics (failure conditions should look the same on all systems)



Objectives:

 
•	Applications written in C using ezBridge on VMS and Tandem had to exchange messages with applications written in (COBOL?) Using MQI under CICS/ESA.

•	System intercommunication using channel protocol over TCP/IP and LU6.2 (that is, A VMS system had to “look” to IBM machine just like another IBM system!).

 
 
MQSeries Platform Rollout



Initially, IBM’s version of MQSeries ran only on mainframe (CICS/ESA, IMS/ESA, and eventually VSE).  The SSI version (which was called MQSeries Version 1) was initially released on VMS, Tandem, AS/400, and Unix (SCO, UnixWare).



In 1994/1995 IBM releases the first three “distributed” platforms running it’s native MQSeries implementation: AIX, OS/2, and AS/400.  The AIX version becomes the “reference port”.



Over time, IBM gradually replaced the SSI version with “ports” of its reference system.



Today - MQSeries runs on over 35 platforms.


Question: What about MSMQ?

Answer: Great if you only want to run on NT platforms (Level 8 Systems built a software adapter to bridge MSMQ and MQSeries).

 


 








Message Flow between Applications

 

MQSeries Objects (the basics)


Queue Manager

A queue manager is that part of an MQSeries product that provides the messaging and queuing services to application programs, through the Message Queue Interface (MQI) program calls.  It controls access to queues and serves as transaction (syncpoint) coordinator for all queue operations.

	Queue manager names must be unique!

Queues

MQSeries defines four types of queues.  A queue instance is fully qualified by its queue manager and queue name.

	Local Queue - an actual queue for which storage is allocated.

	Remote Queue - a definition of a queue on a different queue manager (acts somewhat like a pointer)

	Alias Queue - another name for a local or remote queue.  Typically used to switch queue destinations without modifying program code

	Model Queue - a template whose properties are copied when creating a new dynamic local queue (“ create queue xxx “like” queue yyy).

Some properties of local queues:
 

•	Maximum Message Size
•	Maximum Queue Depth
•	High/Low Factors
•	Enable/Disable Put or Get
•	Persistent/Not Persistent
 
Some (more) properties of local queues:


 
•	Local queues can generate events (messages) under certain conditions (like queue full). 
•	These “event” messages can be used to “trigger” the execution of a program.
 

These events are called trigger messages.  The queue on which they are put is called an Initiation Queue.



Process


 
•	Process defines an application to an MQSeries queue manager.  A process definition object is used for defining applications to be started by a trigger monitor.


 
•	A trigger monitor is a program that listens on an initiation queue and executes commands named in Process definitions.


 

Triggers and Process definitions are useful when you don’t want to deploy long-running programs.  Suppose the message rate is very low (several minutes between requests).  Perhaps it is better to instantiate the program for each message, and then let it exit.

Note: this is the way CICS transaction programs run!

(Did I mention that the folks who designed MQSeries also designed CICS?  Both CICS and MQSeries were developed at Hursley Laboratory in the United Kingdom).
 
Channels


A channel provides a communication path between Queue Managers. There are two types of channels - Message Channels and MQI channels (also called Client channels).

Message channels - provide a communication path between two queue managers on the same, or different, platforms.

A message channel can transmit messages in one direction only. If two-way communication is required between two queue managers, two message channels are required.

	[WHY IS A CHANNEL ONE WAY??]

There are six types of message channels:
 
1.	Sender - initiates connection to Receiver
2.	Server - Accepts request to start from requester, then becomes Sender
3.	Receiver - Passive; waits for initiation sequence form Sender
4.	Requester - Active at start, then becomes Receiver
5.	Cluster-sender (used amongst Cluster Queue Managers)
6.	Cluster-receiver (ditto)
 

 
•	The Sender side of the session is the “transaction coordinator”.

•	Message channels implement a protocol that includes a commitment protocol.

•	Channels recover from failure by agreement:  they must agree on the last committed unit of work [would this be harder if channels were bi-directional??]
 



MQI channels - connect an MQSeries client to a queue manager on a server machine (where a queue manager is defined).  Used for transfer of MQI calls and responses only and is bi-directional.
 
How Messages Move Across Channels

 
Sender-Receiver Channel


 
Requester-Server Channel


(1)	 Transmission Queue is a local queue.
(2)	 Remote Queues “name” a transmission queue, and a remote Queue Manager (QM2) and q local queue on QM2
(3)	 App opens queue that is defined as a remote queue
(4)	 App puts to queue
(5)	 Queue manager places message on transmission queue
(6)	 Message Channel Agent reads message and sends to remote MCA.
(7)	 Remote MCA gives message to Queue Manager QM1
(8)	 QM1 puts message to target queue.
Messages


 
•	A message any arbitrary data that one program wants to send to another. This data is called the application data.

•	A message needs to include other information, such as its destination and possibly a return address. This type of data is called the message descriptor
 



There are four types of messages:

 
1.	A request message is used by one program to ask another program for something (usually data). A request message needs a reply.

2.	A reply message is used in response to a request message.

3.	A one-way message, as you would expect, doesn’t need a reply, though it can carry data.

4.	A report message is used when something unexpected occurs. For example, if the data in a reply message is not usable, the receiving program might issue a report message.
 


 
•	Most useful report messages are generated by the Queue Manager.  For example, Delivery confirmation.
 


 
•	Messages can have a “time-to-live”, called Expiry.  A message that has not been delivered before its expiration is removed (not given to an app) 

 
•	What to do with undeliverable messages? Each queue manager can have a dead-letter queue.
 

 
Messages, continued



 
•	Messages can be individually designated persistent or non-persistent (persistent messages are logged to enable recovery)
 

 
•	Message Correlator - select which message to get from queue

•	Message Priority - retrieve messages in different order of put
 

 
•	Segmented Messages - allows ending of VERY LARGE messages (> 100 MB)

•	A message can contain a “reply to” address (the name of a Queue Manager and Queue).  This tells the receiving application where any response should be sent. 


 
•	Messages are added and removed from queues in Units of Work

•	The smallest Unit of Work is one message.

•	Units of work are atomic.
 

•	When an app reads a message from a queue, a message “appears” to have been removed, but in fact, it is still in storage until the app “commits” the unit of work.

 

MQSeries Transaction Support


Unit of recovery - a piece of work that changes data from one point of consistency to another.

Syncpoint  - A  point of consistency (also called a or  commit point). It is a moment at which all the recoverable data that an application program accesses is consistent.



 


•	Applications are responsible for delimiting the beginning and end of a transaction.  How can messaging be coordinated with a data base update?

•	MQSeries is XA compliant and can operate with other XA compliant systems as either a transaction manager (coordinator) or resource manager (particpant).

Some examples: Sybase, DB2, Oracle.
 
MQSeries Logging and Recovery


•	All operations that affect the “state” of the Queue Manager and its objects are logged to a log file.

•	What is “state”?

1.	Object definitions (queue manager, queues, processes, channels, etc)

2.	Queue content (messages)

3.	What about message channel state?

Message channel states are logged separately by each channel.

•	Two forms of Logging

1.	Circular – log records are written sequentially across several files, then “wrap” back to the first file.

2.	Linear - log records are written sequentially across files. New files are allocated as current files fill. No automatic reuse of file space!


Problem:  Length (in time)  of longest running transaction vs amount of writes to log determines  size of log needed.


Observations:

•	Circular logging is easy to manage, but is fatal if log is damaged (hard to backup circular logs!).

•	Linear logging is hard to maintain but provides for archiving of previous logs (still a problem if “current” log is damaged).

MQI – The MQSeries Programming Interface

•	MQCONN 	– Connect to queue manager
•	MQDISC 	– Disconnect from queue manager
•	MQOPEN 	– Open object
•	MQCLOSE – Close object
•	MQPUT 	– Put message
•	MQPUT1 	– Put one message
•	MQGET 	– Get message
•	MQBEGIN 	– Begin unit of work
•	MQCMIT 	– Commit
•	MQBACK 	– Back out
•	MQINQ 	– Inquire about object attributes
•	MQSET 	– Set object attributes


Language Support:

•	C
•	C++
•	Cobol
•	JAVA (native and JMS)
•	PL/I
•	System 390 Assembler
•	TAL (Tandem)
•	Visual Basic




For More Information:   http://www-4.ibm.com/software/ts/mqseries/
 
Benefits of MQSeries

Interoperabilty
 
•	across dissimilar networks
•	between different computing environments

Asynchrony
Eliminates the time dependency between applications (both apps must be alive AND have a session in synchronous models).

Fewer Network Sessions
	Only Queue Mangers need to communicate using network sessions.

Administered Objects
Improves manageability of BIG systems -
Can monitor the state of a queue to determine if apps are doing what they should:

 
•	Does any process have queue open for reading or writing?
•	Has a high water mark been reached?
•	How many messages have been added and removed in a measured interval?
 

Message Persistence == Assured Delivery
Queues in stable storage retain messages even if applications fail.
Even memory-only queues persist if at least the Queue Manager stays up.

Transaction Support
 
•	Queue operations are just like reads and writes in a database transaction!
•	Can we combine queue operations AND database operations atomically?  (YES!)
 
	

# 