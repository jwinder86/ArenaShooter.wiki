## Network Architecture
There are a few options for network architecture, some of which are more preferable than others.

#### Authoritative Server
In this model, the server runs the game while clients simply predict the server's state between updates.  Clients are also responsible for sending inputs to the server, although the server is ultimately responsible for deciding what to do with the inputs.  There can be some range here in what counts as a client input, ranging from "I pressed the move forward button" to "I am moving forward" to "My position is <x, y, z> and my velocity is <x2, y2, z2>", where each gives the client more authority.  

The downside of this approach is delay and stuttering problems for the clients.  Delay can occur for clients since they have to wait for the server to receive their input and then transmit the outcome (updated game state) to them.

#### Peer-to-Peer
In this model, each client fully simulates their own game while trying to get updates from the other clients.  This is not recommended because of the ability for clients to get out of sync and be unable to restore synchronization.

## Connection management
Everything involved in establishing and maintaining a connection, as well as synchronization of things other than game state.

## GameObject synchronization
Some objects need to by synchronized in realtime.  There are two primary components needed to simulate a realtime sync:  state information and prediction information.

#### State information
State information is the most important, since it overrides any client predictions and ensures that the client matches the server.

State information represents the current state of the object at a given point in time.  This includes things such as position, rotation, hit points, animation playing, etc.

#### Prediction information
This information is less important that state information, as it's only used to improvise when server state is unavailable.

Prediction information is used by the client to predict how GameObject state will change when it doesn't hear from the server.  Since the network sync rate is usually less than the frame rate, the client will frequently need to render a frame without up-to-date state information from the server.  This includes things like velocity.

###### Prediction Smoothing
Smoothing can be used when the client's prediction doesn't match the server's transmitted state.  Rather than the GameObject state jumping immediately to the server's state, the client will interpolate between the client's prediction and the server state for a few frames.  The goal of this is to prevent stuttering.

## Event Syncronization
We also need to synchronize one-off events.  This can represent events such playing particle effects or sounds.  