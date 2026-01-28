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

* MEM_BUFFER_RING: Defines a ring buffer starting at `initial_size`, maxing at `max_size`, with a grow size of `step_size`
* MEM_BUFFER_POOL: Defines a continuous pool buffer divided into blocks of `step` size. Starts at `initial_size`, maxes at `max_size`, and grows by `step_size`.
* MEM_BUFFER_FILE: Defines a one-shot buffer. Behavior TBD.

## Flags

* BUFFER_SECURE_MODE: This flag being set causes data in the buffer to be erased under the following conditions:
    * A ring buffer pop operation - erases the bytes popped
    * Any buffer shrink operation, after consolidation, the to-be-released region is erased first
    * The buffer context is about to be destroyed
    * _This is mainly used in the TLS memory objects_
* BUFFER_LOCK_SIZE: This flag prevents the membuffer from growing beyond its initial_size.
* BUFFER_USER_ALLOC: Indicates the buffer object is owned by the user, not lwIP. This mainly doesn't count its usage against the lwIP max heap. **If you are not passing this flag to custom membuffers, you will eat up lwIP heap**.