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
<h2>Next: <a href="https://github.com/MajidRezaei42/ExamR3_filter/wiki/Testing">Testing</a></h2></body></html>