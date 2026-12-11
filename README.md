# Distributed Satellite Network Simulation (C + MPI)

A distributed system written in **C with MPI** that simulates satellites and ground stations working together. Every node is a separate MPI process. The nodes only talk by sending messages to each other. There is no shared memory and no central database.

Built for the course *Principles of Distributed Computing* (HY-486, University of Crete, Spring 2024).

**Skills shown:** MPI point-to-point messaging, custom MPI datatypes (`MPI_Type_create_struct`), leader election, broadcast and convergecast on rings and trees, event-driven coordination, C and Make.

---

## What it does

The system has three kinds of processes:

| Role | Ranks | What it does |
|------|-------|--------------|
| **Satellites** | `0 … N/2-1` | Store temperature measurements, a health status (%) and a 3D position (lat, lon, alt). They are linked in a **ring**. |
| **Ground stations** | `N/2 … N-1` | Ask satellites for data and health checks. They are linked in a **tree** with no fixed root. |
| **Coordinator** | `N` (last rank) | Reads a test file of events and sends commands to the right processes. It waits for each event to finish before moving on. |

```
        Satellites (ring)                 Ground stations (tree)

          0 ─── 1                               8
         /       \                              |
        4         2                             6
         \       /                            /   \
          ── 3 ──                            5     7
                                             |
                                             9
                     ▲                 ▲
                     └── Coordinator ──┘
                      (reads N10.txt)
```
*(Example layout for the 10-node test file.)*

## How it works

1. **Build the tree.** `CONNECT a b` events link ground stations. Each link is confirmed with an ACK handshake, so the coordinator knows the tree is ready.
2. **Elect two leaders.**
   - *Satellite leader:* the satellites exchange IDs with neighbours further and further around the ring, and the highest ID wins.
   - *Ground station leader:* a tree election (STtoLeader). Leaves start an `ELECT` convergecast towards the middle of the tree, and the node where the messages meet becomes leader.
   - Both leaders report back to the coordinator, which tells each group who the other leader is.
3. **Load data.** `ADD_STATUS`, `ADD_METRIC`, `ADD_ST_COORDINATES` and `ADD_GS_COORDINATES` fill each satellite and ground station with its data.
4. **Serve requests.**
   - `STATUS_CHECK`: the ground station leader broadcasts down the tree, and every station computes its distance to the satellite with the **Haversine formula**. A convergecast finds the closest station, which then asks the satellite for its health status.
   - `AVG_EARTH_TEMP`: the ground station leader forwards the request to the satellite leader. The value travels around the ring, every satellite adds its own reading for that timestamp, and the average comes back.
   - `SYNC`: every ground station reports how many status checks it did. The totals are summed up the tree and printed by the leader and the coordinator.
   - `PRINT`: prints the stored status and temperature results.
5. **Shut down.** The coordinator tells all processes to terminate.

## Project structure

```
project2.c        Main program: roles, elections, event handling
readEvent.c       Coordinator: parses the test file and sends events
ring_broadcast.c  Ring broadcast helper
haversine.c       Distance between two geographic points
header.h          Shared structs, message tags and MPI datatypes
makefile          Build with mpicc
N10.txt, N30.txt  Test scenarios (10 and 30 worker processes)
```

## Build and run

You need an MPI installation (Open MPI or MPICH). On Ubuntu or Debian:

```bash
sudo apt install openmpi-bin libopenmpi-dev
```

Build:

```bash
make
```

The input file is set in `project2.c` (the `readEvent(...)` call in `main`). Set it to `N10.txt`, rebuild, and run with **N + 1** processes (10 workers + 1 coordinator):

```bash
mpirun -np 11 ./project2
# add --oversubscribe if your machine has fewer than 11 cores
```

### Example output (N10.txt)

```
SATELLITE LEADER IS 4
GROUND STATION LEADER IS 6
Process with minimum distance: 5 and connect with 0
Process with minimum distance: 7 and connect with 2
...
AVG TEMPERATURE IS 30.040000
TOTAL STATUS CHECKS WERE 4
COORDINATOR REPORT:TOTAL STATUS CHECKS WERE 4
```

## Test file format

Each line of the test file is one event:

```
CONNECT <gs_rank> <neighbor_rank>
START_LELECT_ST
START_LELECT_GS
ADD_STATUS <sat_id> <status>
ADD_METRIC <sat_id> <temperature> <HH:MM:SS DD/MM/YYYY>
ADD_ST_COORDINATES <sat_id> <lat> <lon> <alt>
ADD_GS_COORDINATES <gs_id> <lat> <lon> <alt>
STATUS_CHECK <sat_id> <lat> <lon> <alt>
AVG_EARTH_TEMP <HH:MM:SS DD/MM/YYYY>
SYNC
PRINT
```

## Known limitations

- The input file name is set in the code, not passed as an argument.
- The 30-node scenario (`N30.txt`) currently crashes with a segmentation fault. The 10-node scenario runs from start to end.
- `PRINT` writes results to the terminal instead of one file per process.

## Author

**Ntenis Sampani** · [GitHub](https://github.com/DennisSab)
