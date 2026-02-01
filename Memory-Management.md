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

## Reading/Writing/Allocating Membuffers

**Ring Buffers**

```
// writes data to the buffer
bool mem_buffer_push(struct mem_buffer *mb, const uint8_t *data, size_t len);

// reads data from the buffer and removes it
size_t mem_buffer_pop(struct mem_buffer *mb, uint8_t *out, size_t len);

// reads data from the buffer without removing it
bool mem_buffer_peek(const struct mem_buffer *mb, size_t offset, uint8_t *out, size_t len);
```

Ring buffers also support asynchronous reading via a _drain function_. You can enable this like so:

```
// Configure the drain function internally
bool mem_buffer_set_drain(struct mem_buffer *mb, mem_drain_fn drain_fn, void *drain_fn_data);

// Invoke the drain callback function
size_t mem_buffer_drain(struct mem_buffer *mb, size_t budget);
```

The drain function has a prototype of: `typedef size_t (*mem_drain_fn)(struct mem_buffer *mb, void *user, size_t budget);`.

The use of this would be: if you have an async API, a USB timer, or lwIP timer, you can write a callback function for that API that would use the `mem_buffer_drain` function which would pop _budget_ items off the ring buffer. An _item_ can be whatever you define it as--either a bunch of fixed size objects, zero-terminated strings, length-prefixed segments. Your drain function would be responsible for parsing the buffer using a combination of _peek_ and _pop_ to read up to _budget_ items.

_Note, this doesn't have to be done async. You can call pop/peek yourself synchronously. The async API is something I designed specifically for ring buffers to give me more control over how TLS, Ethernet (and possibly later the socket API if I write one) can handle data and timing, so I just made it forward-facing in case anyone finds it useful._

**Pool Buffers**

```
// Wrapper for standard malloc - returns a pointer to a free block in the pool
void *mem_buffer_malloc(struct mem_buffer *mb, size_t size);

// Wrapper for standard free - frees a block in the pool
void mem_buffer_free(struct mem_buffer *mb, void *ptr);
```

**File Buffers**

File buffers also use `mem_buffer_malloc` and `mem_buffer_free`, but the usage is slightly different. There is no upfront reserved buffer, only the metadata is initialized. You can allocate, between all buffer slots, up to _max_size_ bytes and/or up to 5 FILE slots before space is out and allocations fail. 

* FILE type buffers do not trigger pressure mechanics. 
* FILE type buffers ignore `initial_size` and `step_size`.
* FILE type buffers obey the BUFFER_SECURE_MODE and BUFFER_USER_ALLOC flag. They ignore the BUFFER_LOCK_SIZE flag.

_It should go without saying that you should be opting to read files like programs and appvars in-place instead of copying them all to RAM. Only use this buffer type if you need to keep a copy of a file's contents or if you need to transform/decrypt the file (ex: PKCS#8 encrypted private key)._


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

### Internal Throttling

* Ethernet TX: Errors at critical
* Ethernet RX: As pressure rises, USB RX callbacks are registered less frequently or paused entirely
* TLS: As pressure rises, ALTCP window updates are sent less frequently
* lwIP pools: Frequency of intake from Ethernet RX ring slows down

### User Throttling

If you are using the membuffer API in your own program (in addition to its use in lwIP, you have the ability to control buffer behavior based on its pressure. You would typically do this by registering a _pressure callback function_ to your membuffer object that would inform you of changes to the pressure state of that buffer. Within your callback you would respond with behavior that causes frames meant for your app to come slower. Some examples of this behavior are:

* slow down request frequency of any content that is requested at regular intervals
* slow down refresh rate of any CPU-intensive behavior (screen updates, computations, etc)

It all depends on your use case. You can set a pressure callback like so:

`void mem_buffer_set_pressure_cb(struct mem_buffer *mb, mem_pressure_cb cb);`

where the pressure callback function is defined as:

`typedef void (*mem_pressure_cb)(struct mem_buffer *mb, size_t requested, enum mem_pressure_level level);`

Example usage in throttling graphics:
```
uint8_t gfx_update_freq_ticks = 1;
uint8_t current_pressure_level = MEM_PRESSURE_NONE;

void my_gfx_pressure_cb(struct mem_buffer *mb, size_t requested, enum mem_pressure_level level) {
    uint8_t delta = (current_pressure_level < level)
        ? (level - current_pressure_level)
        : (current_pressure_level - level);
    if (delta > 7) delta = 7;
    if (current_pressure_level < level) {
        gfx_update_freq_ticks <<= delta;
    } else if (current_pressure_level > level) {
        gfx_update_freq_ticks >>= delta;
        if (gfx_update_freq_ticks == 0) gfx_update_freq_ticks = 1;
    }
    current_pressure_level = level;
}

// your app-network code to fetch graphics would then use gfx_update_freq_ticks to control
// how often updates are requested
```

