# The Arbiter ClientView Object

Halcyon contains what is known as a ClientView object that processes
messages from the simulator and is responsible for general communication
between a client program and the simulator.

To reduce the responsibility of the Halcyon server to perform message
fan-out, we will create virtual client instances for each user connected
to the simulator via an arbiter. This will require a higher level
protocol between the simulator and arbiter that tags the clients that
should receive a message as part of the message body.

We will send messages in batches at a specified rate (30 hz?). This will
ensure that if there are multiple (even dozens of) clients requiring the
same message, they are queued together within the same quantum of time
and sent out as a single flatbuffer.

## Initial message support

We will begin by supporting the ObjectUpdate (full update) and the
TerseUpdate (movement) messages. This will allow users to see the
objects in a scene being streamed live to their view as well as view
objects moving around the scene.

## ObjectUpdate



