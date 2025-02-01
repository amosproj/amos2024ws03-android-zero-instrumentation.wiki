# Runtime Components

![Runtime Components Diagram](https://github.com/user-attachments/assets/be1c2372-f80f-4c03-8b02-1951656bcdba)

## Components

Our Architecture is made up of four smaller components to allow for possible extension in the future.

### eBPF Programs

A single rust crate contains all the eBPF functionality, this is called `backend-ebpf`.
It defines multiple programs for collecting different kinds of events:

- [X] calls to `vfs_write`
- [X] data sent over unix domain sockets
- [X] track number of open file descriptors
- [X] get information gathered during garbage collection
- [X] count JNI references 
- [X] detect SIGQUIT signals to track hanging apps 
- [ ] arbitrary userspace functions
- [ ] arbitrary kernelspace functions
- [ ] usage of `futex`
- [ ] and more see [goals document](https://github.com/amosproj/amos2024ws03-android-zero-instrumentation/blob/main/Documentation/asciidoc/main.adoc)

These eBPF programs are configurable at runtime, allowing dynamic attaching and detaching of programs.
This makes it possible to adjust what events and from what apps to collect.

For communication between Userspace and eBPF programs, maps are used.
The main variants are the `BPF_MAP_TYPE_HASH` and `BPF_MAP_TYPE_RINGBUF`. 

The first one is used for configuration of our eBPF programs. 
As key a combination of `pid` and `tid` is used and the value is the configuration for the specific eBPF program.

The latter is used for sending events from eBPF to the daemon.
Strong ordering and `epoll` makes it the ideal map type for collecting event data.

### Userspace Daemon

The userspace daemon has four jobs.

#### Configuration of eBPF programs

Through aforementioned maps, the userspace daemon can configure the eBPF programs at runtime.
This capability is exposed through a `grpc` API, to make configuration possible from other applications.

#### Collecting events

Also through maps, the userspace daemon collects events and sends them to client over a `grpc` API.

#### Processing events

Between collecting events from eBPF and sending them to clients, events can be further processed:

- [ ] Aggregate
- [ ] Filter
- [ ] Combine
- [ ] For more see [goals document](https://github.com/amosproj/amos2024ws03-android-zero-instrumentation/blob/main/Documentation/

### Client SDK

The client SDK offers convenient APIs targeted at developers over the `grpc` infrastructure.
It is used by our Android application but can also be used in the future to write other clients.

Possible usecases:

- [X] Visualizing events in an Android App
- [ ] Exporting events in Open Telemetry format
- [ ] Sending events to a data warehouse
- [ ] Sending events to databases like Clickhouse
- [ ] Persisting events to disk for later analysis

### Android App

The android application is used for configuration our eBPF programs using the Client SDK.

It should be possible to:

- [X] Visualization of events
- [ ] Raw event logging

# Code Components

![Code Components Diagram](https://github.com/user-attachments/assets/e3a4b4d7-a460-497f-b50d-ae1e626ffb22)

## Isolation

Isolation has high priority:

- Assigning individual components to individual team members
- Faster build and test cycle
- Easier test design

## Abstracting IO

For creating useful and efficient tests, we need to abstract IO operations as much as possible.

Using Rust's traits and Kotlin's interface we can decouple our implementation as much as possible from the real system.
This makes deterministic and fast testing possible.

## Type safety

Both Rust and Kotlin are type safe languages.
For our API we use `grpc` to generate type safe code definitions for both client and server.

## gRPC-API service endpoints

|InitStream(google.protobuf.Empty) returns (stream events.Event)|
|:---|
|Initialize the stream over which all following collected events will be sent. If this gets called multiple times or by different clients, all streams will receive the same data.|

|ListProcesses(google.protobuf.Empty) returns (processes.ProcessList)|
|:---|
|List all processes currently running.|

|GetConfiguration(google.protobuf.Empty) returns (config.Configuration)|
|:---|
|Get the currently set configuration.|

|SetConfiguration(config.Configuration) returns (google.protobuf.Empty)|
|:---|
|Set a new configuration. The old one will be replaced without merging.|

|IndexSymbols(google.protobuf.Empty) returns (google.protobuf.Empty)|
|:---|
|Index all symbols on the whole device into the database. This has to be called once upon startup and every time a package of interest is (re-)installed/updated.|

|SearchSymbols(symbols.SearchSymbolsRequest) returns (symbols.SearchSymbolsResponse)|
|:---|
|Search all symbols for the specified query. Requires an indexing run beforehand.|

|GetSymbolOffset(symbols.GetSymbolOffsetRequest) returns (symbols.GetSymbolOffsetResponse)|
|:---|
|Get the offset of the specified symbol.|