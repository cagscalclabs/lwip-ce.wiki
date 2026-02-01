# Intro & Init

lwIP-CE sports a dynamic malloc-abstraction allocator with pressure detection and throttling. This means that in order to initialize the memory system you must pass a maximum heap size as well as pointers to _malloc_, _realloc_, and _free_.

`mem_init(1024*32, malloc, realloc, free);`

# Membuffer Contexts

The custom allocator works by defining _membuffer_ contexts.

```
// Creates a membuffer context.
/*
 * type = MEM_BUFFER_RING, MEM_BUFFER_POOL, MEM_BUFFER_FILE 
 * initial_size = starting allocation size
 * max_size = maximum grow-to size
 * step_size = grow interval, block size
 * flags = behavior flags: BUFFER_SECURE_MODE, BUFFER_LOCK_SIZE
 *     BUFFER_SECURE_MODE = auto erase used/freed/released memory
 *     BUFFER_LOCK_SIZE = prohibit grow-to, lock size to initial_size
 *     BUFFER_USER_ALLOC = marks the buffer as user-created 
 */
struct mem_buffer *mem_buffer_create(
    enum mem_buffer_type type,
    size_t initial_size,
    size_t max_size,
    size_t step_size,
    uint8_t flags);
```

lwIP internally creates a number of membuffer objects during init: a ring buffer for Ethernet RX/TX and TLS handshake ingestion, and pools of various block-sizes to serve as the pbuf pool. The caller can define their own membuffer objects as well.

## Types

* MEM_BUFFER_RING: Defines a ring buffer starting at `initial_size`, maxing at `max_size`, with a grow size of `step_size`. Ideal for streaming buffers (ex: USB RX/TX, TCP, etc)
* MEM_BUFFER_POOL: Defines a continuous pool buffer divided into blocks of `step` size. Starts at `initial_size`, maxes at `max_size`, and grows by `step_size`. Ideal for fixed block size allocations (ex: pbufs).
* MEM_BUFFER_FILE: Defines a one-shot buffer. Best for opening files when contents need to be worked on (not simply read in place). Behavior TBD.

## Flags

* BUFFER_SECURE_MODE: This flag being set causes data in the buffer to be erased under the following conditions:
    * A ring buffer pop operation - erases the bytes popped
    * Any buffer shrink operation, after consolidation, the to-be-released region is erased first
    * The buffer context is about to be destroyed
    * _This is mainly used in the TLS memory objects_
* BUFFER_LOCK_SIZE: This flag prevents the membuffer from growing beyond its initial_size.
* BUFFER_USER_ALLOC: Indicates the buffer object is owned by the user, not lwIP. This mainly doesn't count its usage against the lwIP max heap. **If you are not passing this flag to custom membuffers, you will eat up lwIP heap**.

## Growing/Shrinking

The default behavior of membuffer objects is that upon creation they allocate `initial_size` bytes. As the buffer fills up to a certain percentage (default 80%) it will begin to grow to accommodate more data. Growth will occur in multiples of `step_size` via `realloc` like so: `grow_by = step_size * N` where N is the smallest multiple of the step size needed to fully hold the data + 1.

As the buffer empties, it begins to check for if it should shrink. A hysteresis with increasing delay is used to ensure that the buffer only begins to shrink when usage falls off for a period of time. A shrink is successful if the timeout is hit and usage is below half of currently-allocated capacity at the time. An example of this behavior is:

```
initial: alloc 2048, max 8096, step 512
    bytes_written: 1024 => usage 1024/2048 50%
    bytes_written: 512 => usage 1536/2048 75%
    bytes_written: 1024 => failure to alloc, grow by step
    realloc 3072 (512 * N, N = next step multiple + one extra step) => usage 2560/3072 83%
    bytes_removed: 512 => usage 2048/3072 67%
    bytes_removed: 512 => usage 1536/3072 50%
    bytes_removed: 512 => usage 1024/3072 33%
    * now below shrink threshold (<50%), wait 5s, if still <50%...
    realloc 2560 (decrease by step size) => usage 1024/2560 40%
    * if below 50% for 10s
    realloc 2048 (decrease by step size) => usage 1024/2048 50%
``` 

Note the hysteresis in -- (1) how we have to stay below 50% for (2) an increasing amount of time -- in order to actually let the buffer shrink. This system is meant to prevent constant grow/shrink and make it more likely a buffer will grow to and then remain at its ideal size based on stack throughput.

## Pressure and Throttling

### Pressure Levels 

Each membuffer can track its own pressure level (usage / max_size). Pressure on a membuffer builds into pressure states defined as:

* MEM_PRESSURE_NONE,
* MEM_PRESSURE_MILD (>70%)
* MEM_PRESSURE_HIGH (>85%)
* MEM_PRESSURE_SEVERE (>90%)
* MEM_PRESSURE_CRITICAL (>95% or cannot grow)

Local membuffer pressure is defined as `pressure = usage / max`.

There is also a `MEM_PRESSURE_GLOBAL` flag that may be and'ed into the pressure level (0x800000). This flag will be set when lwIP is reporting that global pressure is at the indicated level. A user callback can test for that flag to handle or ignore that pressure state. Global pressure is defined as `global_pressure = total_usage / lwIP_heap_max`.

Each membuffer can have a pressure callback function registered. This callback allows the caller to be informed when pressure rises on a membuffer and to handle that pressure accordingly. The callback will be called when the pressure level of the current membuffer object changes and when global pressure changes, in which case the global flag will be set.

```
typedef void (*mem_pressure_cb)(struct mem_buffer *mb, size_t requested, enum mem_pressure_level level);
```

### Throttling

**Internal Throttling**

* Ethernet TX: Errors at critical
* Ethernet RX: As pressure rises, USB RX callbacks are registered less frequently or paused entirely
* TLS: As pressure rises, ALTCP window updates are sent less frequently
* lwIP pools: Frequency of intake from Ethernet RX ring slows down

**User Throttling**

If you are using the membuffer API in your own program (in addition to its use in lwIP, you have the ability to set a pressure behavior yourself for your memory region. This could be something like fetching player data requests less often if your entity data buffer is filling up, or getting screen graphics updates less frequently if your sprite buffer is filling up. To set pressure behavior, use the following function:

`void mem_buffer_set_pressure_cb(struct mem_buffer *mb, mem_pressure_cb cb);`

This takes as arguments a pointer to a membuffer object and a pressure callback function:

`typedef void (*mem_pressure_cb)(struct mem_buffer *mb, size_t requested, enum mem_pressure_level level);`


