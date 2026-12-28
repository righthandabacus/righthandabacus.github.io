---
layout: post
title: "Parallel Discrete-Event Simulation with Null Messages"
date: 2026-12-28
category: blog
---

Discrete event simulation (DES) in its simple form starts with an event heap. The simulation controller runs a loop to consume the earliest event from the heap, which the event may change some state variables and create other events, until the entire heap is depleted. Since the loop needs to run the events in chronological order, and new event may be created with any future timestamp, it is not always possible to process multiple events at once. Hence parallelisation of the simulation is not easy, unless we have some guarantee that events of some timestamp range will not be created.

The Chandy-Misra-Bryant (CMB) algorithm (Chandy and Misra, 1979; Bryant, 1977) is to deliver such promise through *null messages*, which advertise lower bounds on future event timestamps. In the CMB algorithm, the simulation controller only keeps record of the simulation as it has the global view of the entire simulation. The event loop is built into each *logical process* (LP), which is a worker thread with its own clock and event heap. An LP works like an ordinary discrete event simulation. Multiple LPs can run in parallel. Null messages are sent between LPs to synchronize their state to ensure chronological execution of events.

## Example: Computer Network

To demonstrate how to make DES parallelisable, let's simulate a computer network. It is a fat tree topology with 4 pods. Each pod contains 2 edge routers and 2 aggregation routers. Each edge router connects to two hosts. Outside of the pods, there are 4 core routers. The aggregation routers from each pod connects to core routers. The routers has finite queue but all links have a pause/resume mechanism to create back pressure to prevent queue overflow. The hosts ping to each other randomly. The pong message responds to ping are sent after 1 ms processing delay.

Let's define:

- $T$: Exclusive simulation horizon
- $i,j$: Logical processes
- $Q_i$: Pending-event priority queue of LP $i$
- $q_i$: Earliest timestamp in the heap $Q_i$, or $T$ if the heap is empty
- $t(e)$: Timestamp of event $e$
- $H_i$: Minimum incoming timing guarantee at LP $i$
- $B_{ij}$: Latest guarantee from null message from sender LP $i$ to receiver LP $j$
- $L_{ij}$: Guaranteed minimum delay of a newly caused cross-LP effect from $i$ to $j$

An event is defined as a tuple:

$$
e = (t,\text{destination},\text{handler},\text{arguments}).
$$

Executing the handler updates the model state and may schedule further events. The new events can never have a timestamp before the current event. Ordinary DES maintains one priority queue and repeatedly executes its minimum-timestamp event. Time is advanced directly to the next event timestamp.

Let there be the following classes defined to model the network:

- `Node`: A generic node in the network. It defines the following methods:
   - `Node.transmission_done()`: Release a link transmitter and attempt another send
   - `Node.receive_flow_control()`: Apply a PAUSE or RESUME signal to an outgoing port
- `Host`: A host in the network, daughter class of `Node`. It defines:
  - `Host.generate_ping()`: Create a ping and schedule the next generation timer
  - `Host.make_pong()`: Create the response packet after the application delay
  - `Host.receive_packet()`: Consume a ping or pong; schedule a reply if necessary
- `Router`: A router in the network, daughter class of `Node`. It defines:
  - `Router.receive_packet()`: Place a fully received packet in the router's shared FIFO

Note that "event" is the basic unit in DES. A packet may cause multiple events, such as transmission completion, arrival, and flow control signals at several hops.

The ping message is generated using Poisson process. The pong message is generated after a 1 ms delay after receipt. The connections between nodes has a finite bandwidth of $R$ bps, which a packet of size $b$ bytes consumes transmission time of

$$
\tau = \frac{8b}{R}
$$

Over this transmission time, the link is busy. The link is full duplex. The link busy status affects only one direction.

The router use store-and-forward operation with a FIFO queue. Route lookup and internal switching assume to consume no time. A busy or paused link creates head of line blocking. When the router's queue reaches the high watermark $W$, it sends PAUSE to *all* neighbors. RESUME is sent when the queue drops below $\lfloor W/2\rfloor$. A port paused prevents any new transmission from starting but any in-flight transmission can continue. Therefore, the router's queue occupancy may exceed the watermark $W$.

## Partitioning the network into logical processes

With a fat tree parameter $k$, the network has

- $k^3/4$ hosts
- $k^2/2$ edge routers
- $k^2/2$ aggregation routers
- $k$ pods, each containing $k/2$ edge routers, $k/2$ aggregation routers, and $k^2/4$ hosts
- $k^2/4$ core routers, each connects to one aggregation router in each pod

We make each pod and each core router an LP. Therefore the total number of LPs is $k + k^2/4$.

If the pair of hosts that ping to each other are in the same pod, the LP handles it like an ordinary DES. But if the pair are in different pods, multiple LPs are involved. Each LP handles its own events. When a packet is sent across LPs, such as from a pod to a core router, the pod LP handles one event (the packet transmission) and the core router LP enqueues a new event (the packet arrival).

Each LP can run concurrently as a separate DES. To make sure the core router does not proceed with later packets before the packets from the pod have arrived, the pod LP sends *null messages* to the core router LP regularly, to advertise the *earliest* possible timestamp of the next packet that can be sent.

An LP tracks the safe time as the minimum of all the latest timestamps of null messages sent by all neighbors:

$$
H_i=\min_j B_{ji}.
$$

If the LP has no neighbor, it has $H_i=T$. An LP executes the head event from its heap if

$$
q_i < H_i
$$

That is, if the neighbors guaranteed not to send any event earlier than or equal to $H_i$, then LP $i$ is safe to execute event at $q_i < H_i$. The strict inequality is by design. If $q_i = H_i$, then another event with timestamp $q_i$ may still arrive and it may have earlier sort order if considering other factors such as sender and sequence number.

Now consider an LP $i$. If the head event of its heap has a timestamp $q_i$ and it is *safe* to execute, then no further event of timestamp earlier than $q_i$ will be added to the heap. To its neighbor $j$, this LP can send a null message to guarantee that no event earlier than $B_{ij} = q_i + L_{ij}$ will be submitted. This $L_{ij}$ is the *lookahead* for the LP $i$ to $j$. This is also the minimum propagation delay of the link (or links) from $i$ to $j$.

Since this guarantee is about the earliest possible timestamp. LP $i$ can legally submit an event of timestamp $t_1$ and then a null message of earlier timestamp $t_0 < t_1$. Therefore the receiving LP $j$ must keep all events and null messages from its neighbor LP in a queue, preserving the order of arrival, and process them all at once in the next simulation time step. Otherwise, processing the null message first will cause the event violates the guarantee.

The event loop in the LP is as follows:

```text
while not ended
    ingest communication
    H = minimum currently valid incoming bound
    while queue is nonempty and queue.minimum.time < min(H, T):
        execute queue.minimum
    publish outgoing timing guarantees
```

## Why null message allows the simulation to proceed

An LP's clock advances when it executes an event. Incoming null bounds can advance its safe time even while its clock stays fixed. An event may execute when its timestamp is strictly below both the safe time and the simulation horizon.

After each safe batch, including an empty batch, LP $i$ checks whether it can improve its outgoing bounds. To find the earliest possible cause of a new send, it takes the minimum of its next queued timestamp and its incoming safe time. It adds the boundary lookahead $L_{ij}$ and caps the new bound at the horizon. In a silent network, the incoming safe times and positive lookahead keep the bounds moving until every LP can finish.

## Parallelism and overhead

Each LP runs concurrently, such as in multiple threads. The execution of an LP can be blocked by its neighboring LP if the null message carries a timestamp guarantee that is not late enough.

Null messages are not actual packets in the network. They are delivered immediately in the simulation system. However, null message is a special type of event that consumes processing time comparably. Each null message is an overhead to the simulation. The amount of null messages sent scales with the total outgoing LP degrees. In this fat tree example, it is all connections between pods and core routers, which is $2 \times k \times k^2/4 = k^3/2$. Obviously, carefully designing the LP boundaries can help reduce the overhead.

Another factor is the *lookahead interval* $L_{ij}$. This affects how frequent the null messages are sent. Varga et al. (2003) and Lencse and Varga (2010) discuss the performance in detail. Wang et al. (2016) proposed FNM, which uses forecast bounds to reduce the frequency of null messages so that the null messages are not bounded by the lookahead interval $L_{ij}$.

The loop in LP processes all events in the heap until the safe time, then a new null message is sent to the neighbor. The alternative would be to process one event at a time and send a null message afterward. This is a design to reduce the overhead of null messages, by introducing a nested loop, but may hold the neighbors back from proceeding. An improvement would be to limit the number of events processed in a single iteration even if the safe time is not reached.

## Implementation

The code below is the implementation of the fat tree network simulation in Python. Python threads are used to simulate the LPs (for demonstration purposes, GIL is not a concern here).

Some key components of the code:

- `Event`: A `dataclass` for all events. Provides time stamp and sorting order.
- `LogicalProcess`: Defining an LP. Owns state, local heap, and simulation clock.
  - `LogicalProcess.run()`: Independent conservative execution and inbox waiting.
  - `LogicalProcess.receive()`: Apply events and null guarantees, use when processing the FIFO queue by `LogicalProcess.drain_inbox()`.
  - `LogicalProcess.send_nulls()`: Send null messages to neighbors, providing guarantee $\min(T,\min(q_i,H_i)+L_{ij})$.
  - `LogicalProcess.safe_time()`: Determining the incoming uncertainty bound $H_i$.
- `Simulation`: A class for the simulation. As a controller that holds all nodes and LPs together. Does not run the event loop
  - `Simulation.schedule()`: Insert events to an LP, either directly to the heap if the event is local to LP, or to the FIFO queue if the event is across LPs
  - `Simulation.run()`: Start/join LP threads and account for late future envelopes
- `Node.try_send()`: check the link status and send a packet to its neighbor
- `Router.signal_upstream()`: send PAUSE/RESUME signals to all its upstream neighbors
- `Node.pump()`: Call `Node.try_send()` in a loop when there are packets in the queue. If router, calls `Router.signal_upstream()` when necessary.
- `build_fat_tree()`: Build the fat tree topology, setup routing, and assign LPs.
- `connect()`: Connect nodes and setup the link properties. It tracks the LP of each node and setup the corresponding LP synchronization.
- `run_timed()`: Entry point of the simulation program


<script src="https://gist.github.com/righthandabacus/2af8ca535e6476ca1286c95d3a2a8bda.js"></script>

## References

- K. Mani Chandy and Jayadev Misra, “Distributed Simulation: A Case Study in Design and Verification of Distributed Programs” (1979).
  - The main foundation for CMB algorithm
  - §II.B-C on lookahead and predictability; §III on the logical system; §IV for an intuitive explanation; §VI for chronology, correctness, absence of deadlock, and termination
- Randal Everitt Bryant, “Simulation of Packet Communication Architecture Computer Systems,” MIT/LCS/TR-188 (November 1977).
  - Historical foundation motivating concurrent, time-independent simulation of communication-oriented components
  - The abstract on p. 3 explains the separation between simulated behavior and the execution speed of the simulation facility.
- Jun Wang, Zhenjiang Dong, Sudhakar Yalamanchili, and George Riley, “FNM: An Enhanced Null-Message Algorithm for Parallel Simulation of Multicore Systems” (2016)
  - §2.1 and §4 for baseline synchronization and send-when-blocked; §5.4 for enhanced guarantees and correctness; §5.5 for scope; §6.4 for partitioning; §6.5 for forecast overhead.
- Andras Varga, Y. Ahmet Sekercioglu, and Gregory K. Egan, “A Practical Efficiency Criterion for the Null Message Algorithm” (2003)
  - pp.2 to 6 discussed the performance factors of the CMB algorithm
- Gabor Lencse and Andras Varga, “Performance Prediction of Conservative Parallel Discrete Event Simulation” (2010)
  - see p.2 “Assessing Available Parallelism,” and p.6 “Conclusions”
- Nathaniel J. Davis IV, David L. Mannix, Wade H. Shaw, and Thomas C. Hartrum, “Distributed Discrete-Event Simulation Using Null Message Algorithms on Hypercube Architectures” (1990)
  - §§4.2.1-4.2.3 illustrate how topology, workload, and transmission policy interact; §5.1 discusses limitations. Fewer null messages need not produce better execution.
- Larry Soule and Anoop Gupta, “An Evaluation of the Chandy-Misra-Bryant Algorithm for Digital Logic Simulation” (1991)
  - §§5-6 analyze blocked progress and optimizations; §7.3 compares overhead with a centralized-time event-driven baseline; §9 discusses the domain-specific negative result
- Bin Wang et al., “Enhanced Null Message Algorithm for Hybrid Parallel Simulation Systems with Large Disparity in Time Step” (2016)
  - §3.2 illustrates model-specific synchronization and update reduction. It is relevant to the limits of transferring an optimization between simulation models.
