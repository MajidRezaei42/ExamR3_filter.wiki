<html><head></head><body><h1>Functions</h1>
<p>Detailed breakdown of each function in the filter program.</p>
<hr>
<h2>Function Overview</h2>

Function | Purpose | Returns
-- | -- | --
main | Entry point, argument validation | int (0 or 1)
read_all | Read stdin into buffer | int (0 = success, 1 = error)
ft_filter | Find and replace pattern | void
ft_error | Handle errors, cleanup | int (always 1)


<h3>Pattern Matching Loop</h3>
<pre><code class="language-c">j = 0;
while (target[j] &amp;&amp; buffer[i + j] == target[j])
    j++;
</code></pre>
<pre><code>target = "abc"
buffer = "abcdef"
i = 0

j=0: target[0]='a', buffer[0]='a' → match, j++
j=1: target[1]='b', buffer[1]='b' → match, j++
j=2: target[2]='c', buffer[2]='c' → match, j++
j=3: target[3]='\0' → exit loop

j == 3 == target_len → FULL MATCH!
</code></pre>
<h3>Output Asterisks Trick</h3>
<pre><code class="language-c">while (j-- &gt; 0)
    write(1, "*", 1);
</code></pre>
<p>This outputs <code>j</code> asterisks by:</p>
<ol>
<li>Check if <code>j &gt; 0</code></li>
<li>Decrement <code>j</code></li>
<li>Output one <code>*</code></li>
<li>Repeat</li>
</ol>
<pre><code>j = 3:  j-- &gt; 0?  3 &gt; 0 ✓  output *, j becomes 2
j = 2:  j-- &gt; 0?  2 &gt; 0 ✓  output *, j becomes 1
j = 1:  j-- &gt; 0?  1 &gt; 0 ✓  output *, j becomes 0
j = 0:  j-- &gt; 0?  0 &gt; 0 ✗  stop

Output: "***"
</code></pre>
<hr>
<h2>ft_error()</h2>
<h3>Signature</h3>
<pre><code class="language-c">int ft_error(char **to_free)
</code></pre>
<h3>Purpose</h3>
<p>Handle errors by freeing memory, printing error message, and returning 1.</p>
<h3>Code</h3>
<pre><code class="language-c">int	ft_error(char **to_free)
{
	free(*to_free);
	perror("Error");
	return (1);
}
</code></pre>
<h3>Why This Function Exists</h3>
<p>Avoid code duplication. Without it:</p>
<pre><code class="language-c">// Would need to repeat this twice:
if (!buffer)
{
    free(*result);
    perror("Error");
    return (1);
}
// ... later ...
if (bytes &lt; 0)
{
    free(*result);
    perror("Error");
    return (1);
}
</code></pre>
<p>With helper function:</p>
<pre><code class="language-c">if (!buffer)
    return (ft_error(result));
// ... later ...
if (bytes &lt; 0)
    return (ft_error(result));
</code></pre>
<h3>Output Format</h3>
<pre><code>Error: &lt;system error message&gt;
</code></pre>
<p>Example outputs:</p>
<ul>
<li><code>Error: Cannot allocate memory</code></li>
<li><code>Error: Bad file descriptor</code></li>
<li><code>Error: Input/output error</code></li>
</ul>
<hr>
<h2>Function Call Graph</h2>
<pre><code>main()
  │
  ├──→ read_all()
  │       │
  │       └──→ ft_error() [on error]
  │
  └──→ ft_filter()
</code></pre>
<hr>
<h2>Next: <a href="https://claude.ai/chat/Understanding-the-Code">Understanding the Code</a></h2></body></html># Functions

Detailed breakdown of each function in the filter program.

---

## Function Overview

| Function | Purpose | Returns |
|----------|---------|---------|
| `main` | Entry point, argument validation | `int` (0 or 1) |
| `read_all` | Read stdin into buffer | `int` (0 = success, 1 = error) |
| `ft_filter` | Find and replace pattern | `void` |
| `ft_error` | Handle errors, cleanup | `int` (always 1) |

---

## main()

### Signature

```c
int main(int argc, char **argv)
```

### Purpose

- Validate command line arguments
- Orchestrate program flow
- Return appropriate exit code

### Code

```c
int	main(int argc, char **argv)
{
	char	*result;

	if (argc != 2 || argv[1][0] == '\0')
		return (1);
	if (read_all(&result))
		return (1);
	if (result)
	{
		ft_filter(result, argv[1]);
		free(result);
	}
	return (0);
}
```

### Breakdown

| Line | Explanation |
|------|-------------|
| `char *result;` | Pointer to hold input data |
| `argc != 2` | Must have exactly one argument |
| `argv[1][0] == '\0'` | Argument must not be empty |
| `read_all(&result)` | Read stdin, pass address of result |
| `if (result)` | Only process if we got data |
| `ft_filter(...)` | Do the filtering |
| `free(result)` | Clean up memory |

### Flow

```
┌─────────────────┐
│ argc != 2?      │─── YES ──→ return 1
└────────┬────────┘
         │ NO
         ▼
┌─────────────────┐
│ argv[1] empty?  │─── YES ──→ return 1
└────────┬────────┘
         │ NO
         ▼
┌─────────────────┐
│ read_all()      │─── ERROR ─→ return 1
└────────┬────────┘
         │ OK
         ▼
┌─────────────────┐
│ result exists?  │─── NO ──→ return 0 (empty input)
└────────┬────────┘
         │ YES
         ▼
┌─────────────────┐
│ ft_filter()     │
│ free(result)    │
└────────┬────────┘
         │
         ▼
      return 0
```

---

## read_all()

### Signature

```c
int read_all(char **result)
```

### Purpose

Read all data from stdin into a dynamically allocated buffer.

### Why Double Pointer?

We need to modify the caller's pointer:

```c
// In main:
char *result;
read_all(&result);  // Pass ADDRESS of result
// After call, result points to allocated memory
```

### Code

```c
int	read_all(char **result)
{
	char	temp[BUFFER_SIZE];
	char	*buffer;
	int		total;
	ssize_t	bytes;

	*result = NULL;
	total = 0;
	bytes = read(0, temp, BUFFER_SIZE);
	while (bytes > 0)
	{
		buffer = realloc(*result, total + bytes + 1);
		if (!buffer)
			return (ft_error(result));
		*result = buffer;
		memmove(*result + total, temp, bytes);
		total += bytes;
		(*result)[total] = '\0';
		bytes = read(0, temp, BUFFER_SIZE);
	}
	if (bytes < 0)
		return (ft_error(result));
	return (0);
}
```

### Variables

| Variable | Type | Purpose |
|----------|------|---------|
| `temp` | `char[BUFFER_SIZE]` | Temporary storage for each read |
| `buffer` | `char *` | Temporary pointer for safe realloc |
| `total` | `int` | Total bytes read so far |
| `bytes` | `ssize_t` | Bytes returned by last read |

### Step-by-Step Trace

```
Input: "ABCDEF" (6 bytes)
BUFFER_SIZE: 3

Initial:
    *result = NULL
    total = 0

Read 1: bytes = 3, temp = [A][B][C]
    realloc(NULL, 0+3+1) → 4 bytes
    *result → [A][B][C][\0]
    total = 3

Read 2: bytes = 3, temp = [D][E][F]
    realloc(*result, 3+3+1) → 7 bytes
    *result → [A][B][C][D][E][F][\0]
    total = 6

Read 3: bytes = 0 (EOF)
    Exit loop

Return 0 (success)
```

### Memory Growth Visual

```
Read 1:  [A][B][C][\0]
         └─────────┘ 4 bytes

Read 2:  [A][B][C][D][E][F][\0]
         └───────────────────┘ 7 bytes

Read 3:  [A][B][C][D][E][F][G][H][I][\0]
         └─────────────────────────────┘ 10 bytes
```

---

## ft_filter()

### Signature

```c
void ft_filter(char *buffer, const char *target)
```

### Purpose

Scan buffer, replace all occurrences of target with asterisks.

### Code

```c
void	ft_filter(char *buffer, const char *target)
{
	int	i;
	int	j;
	int	target_len;

	target_len = strlen(target);
	i = 0;
	while (buffer[i])
	{
		j = 0;
		while (target[j] && buffer[i + j] == target[j])
			j++;
		if (j == target_len)
		{
			while (j-- > 0)
				write(1, "*", 1);
			i += target_len;
		}
		else
		{
			write(1, &buffer[i], 1);
			i++;
		}
	}
}
```

### Variables

| Variable | Purpose |
|----------|---------|
| `i` | Current position in buffer |
| `j` | Characters matched so far |
| `target_len` | Length of pattern |

### Pattern Matching Loop

```c
j = 0;
while (target[j] && buffer[i + j] == target[j])
    j++;
```

```
target = "abc"
buffer = "abcdef"
i = 0

j=0: target[0]='a', buffer[0]='a' → match, j++
j=1: target[1]='b', buffer[1]='b' → match, j++
j=2: target[2]='c', buffer[2]='c' → match, j++
j=3: target[3]='\0' → exit loop

j == 3 == target_len → FULL MATCH!
```

### Output Asterisks Trick

```c
while (j-- > 0)
    write(1, "*", 1);
```

This outputs `j` asterisks by:
1. Check if `j > 0`
2. Decrement `j`
3. Output one `*`
4. Repeat

```
j = 3:  j-- > 0?  3 > 0 ✓  output *, j becomes 2
j = 2:  j-- > 0?  2 > 0 ✓  output *, j becomes 1
j = 1:  j-- > 0?  1 > 0 ✓  output *, j becomes 0
j = 0:  j-- > 0?  0 > 0 ✗  stop

Output: "***"
```

---

## ft_error()

### Signature

```c
int ft_error(char **to_free)
```

### Purpose

Handle errors by freeing memory, printing error message, and returning 1.

### Code

```c
int	ft_error(char **to_free)
{
	free(*to_free);
	perror("Error");
	return (1);
}
```

### Why This Function Exists

Avoid code duplication. Without it:

```c
// Would need to repeat this twice:
if (!buffer)
{
    free(*result);
    perror("Error");
    return (1);
}
// ... later ...
if (bytes < 0)
{
    free(*result);
    perror("Error");
    return (1);
}
```

With helper function:

```c
if (!buffer)
    return (ft_error(result));
// ... later ...
if (bytes < 0)
    return (ft_error(result));
```

### Output Format

```
Error: <system error message>
```

Example outputs:
- `Error: Cannot allocate memory`
- `Error: Bad file descriptor`
- `Error: Input/output error`

---

## Function Call Graph

```
main()
  │
  ├──→ read_all()
  │       │
  │       └──→ ft_error() [on error]
  │
  └──→ ft_filter()
```

---

## Next: [[Understanding the Code](https://claude.ai/chat/Understanding-the-Code)](Understanding-the-Code)