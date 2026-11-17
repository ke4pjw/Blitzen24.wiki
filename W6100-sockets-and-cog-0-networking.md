The W6100 Ethernet chip has 8 hardware sockets. This page lists what each socket is used for in Blitzen 24 Edge, and how cog 0 uses Spin2 tasks to run four web connections at once. It describes release 2.6.7 (Rocklin), with source file `Blitzen24.spin2` and driver `W6100drv.spin2`. For the cogs and memory, see [Cog and memory map](Cog-and-memory-map).

## Socket map

![W6100 socket map: socket number, protocol and port, and which cog or task uses it](images/w6100_socket_map.svg)

| Socket | Protocol and port | Purpose | Used by | RX / TX buffer |
|---|---|---|---|---|
| 0 | UDP 68 (client), then UDP 53 | DHCP at boot (`dhcpclient()`), then DNS lookups (`dnsresolver()`). The socket is closed after each use. | Cog 0: boot code, then whichever web task needs a lookup | 1 KB / 2 KB |
| 1 | TCP 80, listen | Web server | Cog 0, task 0 | 2 KB / 2 KB |
| 2 | TCP 80, listen | Web server | Cog 0, task 1 | 2 KB / 2 KB |
| 3 | UDP 5568 (E1.31) or UDP 4048 (DDP) | Pixel data, depending on the input protocol setting | Fast-RX cog. Cog 0 opens the socket in `openrx()`, then starts the cog in `startrx()`. | 4 KB / 2 KB |
| 4 | TCP 80, listen | Web server | Cog 0, task 3 | 2 KB / 2 KB |
| 5 | TCP 80, listen | Web server | Cog 0, task 2 | 2 KB / 2 KB |
| 6 | TCP client to port 80 | Connects to the firmware server: the version check on the Config page (`configjs()`), and the manifest and file downloads for OTA (`getURL()`) | Cog 0: the web task serving that page | 2 KB / 2 KB |
| 7 | UDP 5353, multicast | mDNS, so `hostname.local` resolves (`MDNSopen()`, `mdnscheck()`, `MDNSbeacon()`) | Cog 0, task 0 | 1 KB / 2 KB |

The RX buffers add up to the W6100's 16 KB. Socket 3 gets 4 KB so that two full 1440-byte DDP packets fit. Sockets 0 and 7 get 1 KB because their packets are small.

### Socket interrupts (SIR)

Cog 0 does not poll each socket. It sets the W6100 `SIMR` register to `%1011_0110`, which turns on the interrupt bits for Sockets 1, 2, 4, 5 and 7. One read of the `SIR` register then shows which of those sockets have activity. Socket 3 is not in the mask: the fast-RX cog polls it directly. Sockets 0 and 6 are not in the mask either: the code that opens them waits for its own reply.

## Cog 0 task switching

![Cog 0 task switching: four web tasks pass cog 0 round-robin with TASKNEXT, and task 0 reads SIR for all of them](images/cog0_task_switching.svg)

Cog 0 runs four copies of the web server, one per listening socket. It uses Spin2 cooperative multitasking:

- After boot, cog 0 starts tasks 1, 2 and 3 with `TASKSPIN`, each with its own 1024-long stack (`task_stack_1` to `task_stack_3`). Then it calls `httpd()` itself as task 0.
- The tasks are **cooperative**: a task runs until it calls `TASKNEXT()`, and then the next task runs. No task is ever interrupted in the middle of its work.
- Each task keeps its request state in its own `ctx[TASKID()]` slot: a 4 KB read buffer, the file path, an 8 KB `webbuff`, the open file handle, and the connection's MSS.

### The dispatcher in task 0

Reading `SIR` is one W6100 bus transaction. Each task reads it once per turn, and checks its own socket's bit. Task 0 also does the dispatching for everyone:

- It sets `socket_ready[1]`, `[2]` or `[3]` when the bit for Socket 2, 5 or 4 is set.
- It answers mDNS queries when the Socket 7 bit is set.

When a task finds its `socket_ready` flag set, it calls `EstablishTCP()` to confirm the connection, and then serves the request.

### Where a task yields

A task calls `TASKNEXT()`:

- on every pass of its wait loop, while it has no connection;
- after each MSS-sized chunk it sends: the response header, each block of a file streamed from SD, and each chunk of a firmware-generated JavaScript reply (`httpflush()`);
- while it waits for `testlock` to apply pixel test settings.

So a large page download is shared out one MSS chunk at a time, and the other connections keep getting turns while it streams.

### Work that does not yield

These run to completion without giving up cog 0, so the other web tasks wait until they finish:

- DHCP at boot. This runs before the tasks start.
- DNS lookups on Socket 0.
- Opening, reading and closing the firmware server connection on Socket 6, apart from the progress updates described below.
- Reading the request, running the POST handlers, and saving the config to SD.

### Caution: Sockets 0 and 6 have no lock

Any web task can use Socket 0 (DNS) or Socket 6 (firmware server), and no lock guards them. Today this is safe only because the code that uses them mostly does not yield. There is one exception: during an OTA download, `getURL()` sends progress to the upgrade log with `sendprogress()` → `httpflush()`, which calls `TASKNEXT()` while Socket 6 is still open. If another browser opened the Config page at that moment, its task would try to use Socket 6 as well. Keep this in mind before adding a `TASKNEXT()` anywhere in the Socket 0 or Socket 6 code.
