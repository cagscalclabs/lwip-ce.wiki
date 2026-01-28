# Intro & Init

lwIP-CE sports a dynamic malloc-abstraction allocator with pressure detection and throttling. This means that in order to initialize the memory system you must pass a maximum heap size as well as pointers to _malloc_, _realloc_, and _free_.

`mem_init(1024*32, malloc, realloc, free);`

# Membuffer Contexts

The custom allocator works by defining _membuffer_ contexts.

```
// Creates a membuffer context.
/*
 * type = MEM_BUFFER_RING, MEM_BUFFER_POOL, MEM_BUFFER_FILE 
 * owner = Process owner ID (should be >= MEM_BUF_OWNER_USER) if caller-used
 * initial_size = starting allocation size
 * max_size = maximum grow-to size
 * step_size = grow interval, block size
 * flags = behavior flags: BUFFER_SECURE_MODE, BUFFER_LOCK_SIZE
 *     BUFFER_SECURE_MODE = auto erase used/freed/released memory
 *     BUFFER_LOCK_SIZE = prohibit grow-to, lock size to initial_size
 */
struct mem_buffer *mem_buffer_create(
    enum mem_buffer_type type,
    enum mem_buffer_owner owner,
    size_t initial_cap,
    size_t max_cap,
    size_t step,
    uint8_t flags);
```

