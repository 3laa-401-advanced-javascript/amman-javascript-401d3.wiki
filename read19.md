# Message Queues
A message queue is a queue of messages sent between applications. It includes a sequence of work objects that are waiting to be processed

>A message queue provides a lightweight buffer which temporarily stores messages, and endpoints that allow software components to connect to the queue in order to send and receive messages

message: A message is the data transported between the sender and the receiver application
Message queues: allow different parts of a system to communicate and process operations asynchronously
event is What event has happened during transporting data (delete, add, update or connection lost ...etc)
payload:payload is the part of transmitted data that is the actual intended message. Headers and metadata are sent only to enable payload delivery