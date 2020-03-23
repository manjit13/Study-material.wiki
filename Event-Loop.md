Javascript Engine runtime implementation
Stach of FRAMES:
Each time a function is called a frame is generated and pushed into stack with variables and arguments.
let us assume a function bar is called inside another funtion foo, stack will have two frames, first foo and on top bar, when bar is returs, the frame is poped out of stack and eventually stack will be empty.

HEAP: Objects are allocated in Heap(which is unstructured large region of memory)

QUEUE:
Javascript also uses a message queue, each msg has associated function which get called to handle the msg. At some point during event loop, runtime starts handliing the msges in the queue (i.e. msg i sremoved from the queue and , corresponding function is called, with msg as input parameter)

Eventloop:
why named so?
while(queue.waitForMsg()) {
 queue.processMsg()
}

Run to completion: 
Javascript is single threaded, each msg is processes completely and cannot be preempted(unlike c++), if some message is
taking too long, browser will show "script is taking too long to run "

Adding message process: 



