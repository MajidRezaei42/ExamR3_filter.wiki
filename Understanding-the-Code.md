<html><head></head><body><h1>Understanding the Code</h1>
<p>Deep dive into the key concepts used in the filter program.</p>
<hr>
<h2>Table of Contents</h2>
<ol>
<li><a href="https://claude.ai/chat/199aa2e8-db18-463e-9566-4e62d1a1e85a#double-pointers">Double Pointers</a></li>
<li><a href="https://claude.ai/chat/199aa2e8-db18-463e-9566-4e62d1a1e85a#the-read-system-call">The read() System Call</a></li>
<li><a href="https://claude.ai/chat/199aa2e8-db18-463e-9566-4e62d1a1e85a#dynamic-memory-with-realloc">Dynamic Memory with realloc()</a></li>
<li><a href="https://claude.ai/chat/199aa2e8-db18-463e-9566-4e62d1a1e85a#the-memmove-function">The memmove() Function</a></li>
<li><a href="https://claude.ai/chat/199aa2e8-db18-463e-9566-4e62d1a1e85a#error-handling-with-perror">Error Handling with perror()</a></li>
</ol>
<hr>
<h2>Double Pointers</h2>
<h3>The Problem</h3>
<pre><code class="language-c">void bad_function(char *ptr)
{
    ptr = malloc(100);  // Only changes LOCAL copy!
}

int main()
{
    char *my_ptr = NULL;
    bad_function(my_ptr);
    // my_ptr is STILL NULL!
}
</code></pre>
<h3>Why It Fails</h3>
<p>C passes arguments <strong>by value</strong>. The function receives a COPY of the pointer.</p>
<pre><code>main:
    my_ptr ──→ NULL

bad_function receives COPY:
    ptr ──→ NULL  (separate copy)
    ptr ──→ [allocated memory]  (only copy changes)

After function returns:
    my_ptr ──→ NULL  (unchanged!)
</code></pre>
<h3>The Solution: Pass Address</h3>
<pre><code class="language-c">void good_function(char **ptr)
{
    *ptr = malloc(100);  // Modifies original through address!
}

int main()
{
    char *my_ptr = NULL;
    good_function(&amp;my_ptr);  // Pass ADDRESS of my_ptr
    // my_ptr now points to allocated memory!
}
</code></pre>
<h3>How It Works</h3>
<pre><code>main:
    my_ptr ──→ NULL
       │
       │ &amp;my_ptr (address of my_ptr)
       ▼
good_function:
    ptr ──→ [address of my_ptr]
    *ptr = malloc(...)  // *ptr IS my_ptr!

After function:
    my_ptr ──→ [allocated memory]  ✓
</code></pre>
<h3>In Our Code</h3>
<pre><code class="language-c">int read_all(char **result)  // Receives address
{
    *result = NULL;          // Sets main's variable to NULL
    // ...
    *result = buffer;        // Updates main's variable
}

int main()
{
    char *result;
    read_all(&amp;result);       // Pass address
    // result is now set!
}
</code></pre>
<hr>
<h2>The read() System Call</h2>
<h3>Signature</h3>
<pre><code class="language-c">ssize_t read(int fd, void *buf, size_t count);
</code></pre>
<h3>Parameters</h3>

Parameter | Description
-- | --
fd | File descriptor (0 = stdin)
buf | Buffer to store data
count | Maximum bytes to read


<h3>Why stderr?</h3>
<ul>
<li>stdout is for <strong>program output</strong></li>
<li>stderr is for <strong>error messages</strong></li>
<li>They can be redirected separately</li>
</ul>
<pre><code class="language-bash">./filter abc &gt; output.txt 2&gt; errors.txt
#            └── stdout    └── stderr
</code></pre>
<h3>In Our Code</h3>
<pre><code class="language-c">int ft_error(char **to_free)
{
    free(*to_free);
    perror("Error");   // Prints "Error: &lt;message&gt;" to stderr
    return (1);
}
</code></pre>
<p>This satisfies the requirement:</p>
<blockquote>
<p>"you must write "Error: " followed by the error message in stderr"</p>
</blockquote>
<hr>
<h2>Putting It All Together</h2>
<h3>Data Flow</h3>
<pre><code>┌─────────────────────────────────────────────────────────┐
│                      STDIN                               │
└─────────────────────────┬───────────────────────────────┘
                          │
                          ▼ read()
┌─────────────────────────────────────────────────────────┐
│                  temp[BUFFER_SIZE]                       │
│                 Fixed-size buffer                        │
└─────────────────────────┬───────────────────────────────┘
                          │
                          ▼ realloc() + memmove()
┌─────────────────────────────────────────────────────────┐
│                     *result                              │
│              Dynamically growing buffer                  │
└─────────────────────────┬───────────────────────────────┘
                          │
                          ▼ ft_filter()
┌─────────────────────────────────────────────────────────┐
│                      STDOUT                              │
│              Filtered output with ***                    │
└─────────────────────────────────────────────────────────┘
</code></pre>
<h3>Memory Lifecycle</h3>
<pre><code>1. main() declares: char *result;
                    result → [undefined]

2. read_all(&amp;result):
   *result = NULL;
                    result → NULL

3. First realloc:
   buffer = realloc(NULL, bytes + 1);
   *result = buffer;
                    result → [allocated memory]

4. Loop continues, memory grows...

5. Back in main():
   ft_filter(result, argv[1]);  // Use memory
   free(result);                 // Release memory
                    result → [freed/invalid]

6. return 0;                     // Exit cleanly
</code></pre>
<hr>
<h2>Next: <a href="https://claude.ai/chat/Testing">Testing</a></h2></body></html># Understanding the Code

Deep dive into the key concepts used in the filter program.

---

## Table of Contents

1. [[Double Pointers](https://claude.ai/chat/199aa2e8-db18-463e-9566-4e62d1a1e85a#double-pointers)](#double-pointers)
2. [[The read() System Call](https://claude.ai/chat/199aa2e8-db18-463e-9566-4e62d1a1e85a#the-read-system-call)](#the-read-system-call)
3. [[Dynamic Memory with realloc()](https://claude.ai/chat/199aa2e8-db18-463e-9566-4e62d1a1e85a#dynamic-memory-with-realloc)](#dynamic-memory-with-realloc)
4. [[The memmove() Function](https://claude.ai/chat/199aa2e8-db18-463e-9566-4e62d1a1e85a#the-memmove-function)](#the-memmove-function)
5. [[Error Handling with perror()](https://claude.ai/chat/199aa2e8-db18-463e-9566-4e62d1a1e85a#error-handling-with-perror)](#error-handling-with-perror)

---

## Double Pointers

### The Problem

```c
void bad_function(char *ptr)
{
    ptr = malloc(100);  // Only changes LOCAL copy!
}

int main()
{
    char *my_ptr = NULL;
    bad_function(my_ptr);
    // my_ptr is STILL NULL!
}
```

### Why It Fails

C passes arguments **by value**. The function receives a COPY of the pointer.

```
main:
    my_ptr ──→ NULL

bad_function receives COPY:
    ptr ──→ NULL  (separate copy)
    ptr ──→ [allocated memory]  (only copy changes)

After function returns:
    my_ptr ──→ NULL  (unchanged!)
```

### The Solution: Pass Address

```c
void good_function(char **ptr)
{
    *ptr = malloc(100);  // Modifies original through address!
}

int main()
{
    char *my_ptr = NULL;
    good_function(&my_ptr);  // Pass ADDRESS of my_ptr
    // my_ptr now points to allocated memory!
}
```

### How It Works

```
main:
    my_ptr ──→ NULL
       │
       │ &my_ptr (address of my_ptr)
       ▼
good_function:
    ptr ──→ [address of my_ptr]
    *ptr = malloc(...)  // *ptr IS my_ptr!

After function:
    my_ptr ──→ [allocated memory]  ✓
```

### In Our Code

```c
int read_all(char **result)  // Receives address
{
    *result = NULL;          // Sets main's variable to NULL
    // ...
    *result = buffer;        // Updates main's variable
}

int main()
{
    char *result;
    read_all(&result);       // Pass address
    // result is now set!
}
```

---

## The read() System Call

### Signature

```c
ssize_t read(int fd, void *buf, size_t count);
```

### Parameters

| Parameter | Description |
|-----------|-------------|
| `fd` | File descriptor (0 = stdin) |
| `buf` | Buffer to store data |
| `count` | Maximum bytes to read |

### Return Values

| Value | Meaning |
|-------|---------|
| `> 0` | Number of bytes read |
| `0` | End of file (EOF) |
| `-1` | Error occurred |

### Important: May Return Less!

```c
bytes = read(0, buffer, 100);
// bytes could be 100, or 50, or 1, or 0, or -1
// NEVER assume you get what you asked for!
```

### Why Variable Returns?

- Data arrives in chunks (network, pipes)
- File ends before buffer fills
- System interrupts

### Visual Example

```
Request: read(0, buf, 100)  "Give me 100 bytes"

Scenario 1: Full buffer
    Returns: 100
    buf: [100 bytes of data]

Scenario 2: Partial data
    Returns: 37
    buf: [37 bytes][garbage...]

Scenario 3: End of file
    Returns: 0
    buf: [unchanged]

Scenario 4: Error
    Returns: -1
    buf: [unchanged]
    errno: set to error code
```

---

## Dynamic Memory with realloc()

### Signature

```c
void *realloc(void *ptr, size_t size);
```

### What It Does

1. Allocates NEW memory of requested size
2. Copies old content to new location
3. Frees old memory
4. Returns pointer to new memory

### Special Cases

| Input | Behavior |
|-------|----------|
| `realloc(NULL, size)` | Same as `malloc(size)` |
| `realloc(ptr, 0)` | Same as `free(ptr)` |
| `realloc(ptr, size)` fails | Returns NULL, **old memory NOT freed** |

### The Safety Pattern

```c
// DANGEROUS:
result = realloc(result, new_size);
// If realloc fails, result becomes NULL
// Original memory is leaked!

// SAFE:
buffer = realloc(result, new_size);
if (!buffer)
{
    free(result);  // Can still free original!
    return (error);
}
result = buffer;  // Only update if successful
```

### Visual: Memory Growing

```
Initial: result = NULL

Call: realloc(NULL, 5)
    result → [?][?][?][?][?]
             └─ 5 bytes ─┘

Call: realloc(result, 10)
    Step 1: Allocate 10 bytes
            [?][?][?][?][?][?][?][?][?][?]
    
    Step 2: Copy old content
            [A][B][C][D][E][?][?][?][?][?]
            └── from old ──┘
    
    Step 3: Free old memory
    
    Step 4: Return new pointer
    result → [A][B][C][D][E][?][?][?][?][?]
             └───────── 10 bytes ─────────┘
```

---

## The memmove() Function

### Signature

```c
void *memmove(void *dest, const void *src, size_t n);
```

### Purpose

Copy `n` bytes from `src` to `dest`, handling overlapping memory.

### vs memcpy

| Function | Overlapping Memory |
|----------|-------------------|
| `memcpy` | ❌ Undefined behavior |
| `memmove` | ✅ Always safe |

### Why Overlap Matters

```
Buffer: [A][B][C][D][E]

Goal: Copy positions 0-2 to positions 2-4
      [A][B][A][B][C]

With naive left-to-right copy:
    Copy pos 0 to 2: [A][B][A][D][E]
    Copy pos 1 to 3: [A][B][A][B][E]
    Copy pos 2 to 4: [A][B][A][B][A]  ← WRONG! pos 2 was overwritten!

With memmove (right-to-left when needed):
    Copy pos 2 to 4: [A][B][C][D][C]
    Copy pos 1 to 3: [A][B][C][B][C]
    Copy pos 0 to 2: [A][B][A][B][C]  ← CORRECT!
```

### In Our Code

```c
memmove(*result + total, temp, bytes);
```

```
*result: [H][e][l][l][o][?][?][?]
                      ↑
                      total = 5

temp:    [ ][W][o][r][l][d]
         bytes = 6

After memmove:
*result: [H][e][l][l][o][ ][W][o][r][l][d]
                      └──────────────────┘
                      6 bytes copied to position 5
```

---

## Error Handling with perror()

### Signature

```c
void perror(const char *s);
```

### What It Does

1. Prints your string `s`
2. Prints `: ` (colon and space)
3. Prints system error message based on `errno`
4. Prints newline
5. Outputs to **stderr** (not stdout)

### Example

```c
errno = ENOMEM;  // "Cannot allocate memory"
perror("Error");

// Output to stderr:
// Error: Cannot allocate memory
```

### Common errno Values

| errno | Message |
|-------|---------|
| `ENOMEM` | Cannot allocate memory |
| `EBADF` | Bad file descriptor |
| `EIO` | Input/output error |
| `EINTR` | Interrupted system call |
| `ENOENT` | No such file or directory |

### Why stderr?

- stdout is for **program output**
- stderr is for **error messages**
- They can be redirected separately

```bash
./filter abc > output.txt 2> errors.txt
#            └── stdout    └── stderr
```

### In Our Code

```c
int ft_error(char **to_free)
{
    free(*to_free);
    perror("Error");   // Prints "Error: <message>" to stderr
    return (1);
}
```

This satisfies the requirement:
> "you must write "Error: " followed by the error message in stderr"

---

## Putting It All Together

### Data Flow

```
┌─────────────────────────────────────────────────────────┐
│                      STDIN                               │
└─────────────────────────┬───────────────────────────────┘
                          │
                          ▼ read()
┌─────────────────────────────────────────────────────────┐
│                  temp[BUFFER_SIZE]                       │
│                 Fixed-size buffer                        │
└─────────────────────────┬───────────────────────────────┘
                          │
                          ▼ realloc() + memmove()
┌─────────────────────────────────────────────────────────┐
│                     *result                              │
│              Dynamically growing buffer                  │
└─────────────────────────┬───────────────────────────────┘
                          │
                          ▼ ft_filter()
┌─────────────────────────────────────────────────────────┐
│                      STDOUT                              │
│              Filtered output with ***                    │
└─────────────────────────────────────────────────────────┘
```

### Memory Lifecycle

```
1. main() declares: char *result;
                    result → [undefined]

2. read_all(&result):
   *result = NULL;
                    result → NULL

3. First realloc:
   buffer = realloc(NULL, bytes + 1);
   *result = buffer;
                    result → [allocated memory]

4. Loop continues, memory grows...

5. Back in main():
   ft_filter(result, argv[1]);  // Use memory
   free(result);                 // Release memory
                    result → [freed/invalid]

6. return 0;                     // Exit cleanly
```

---

## Next: [[Testing](https://claude.ai/chat/Testing)](Testing)