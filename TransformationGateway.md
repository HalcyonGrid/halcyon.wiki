# The Transformation Gateway

The purpose of the transformation gateway is to take a primitive object
supplied in an opensim/OMV internal format and convert it on the fly to
a format that can be read by the web viewer.

The input format will be a flatbuffer serialized version of the current
protobuf primitive snapshot, but containing only the fields necessary to
display the primitive (including physics fields for movement)

The output format will be a google flatbuffer object that mimics the
structure of babylon.js's babylon file format for mesh geometry. This
will be passed back to the arbiter and forwarded directly to the web
viewer.

## Program

The gateway needs to be written in c# and as such it will be structured
as an externally callable application.

## Input/Output

