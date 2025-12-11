<html><head></head><body><h1>Algorithm</h1>
<p>This page explains the algorithm used in the filter program.</p>
<h2>Overview</h2>
<p>The program uses a <strong>two-phase approach</strong>:</p>
<ol>
<li><strong>Read Phase</strong>: Collect all input into memory</li>
<li><strong>Filter Phase</strong>: Scan and replace patterns</li>
</ol>
<hr>
<h2>Phase 1: Reading Input</h2>
<h3>The Challenge</h3>
<p>We don't know how much data will come from stdin. The <code>read()</code> system call returns variable amounts of data.</p>
<h3>The Solution</h3>
<p>Use <code>realloc()</code> to grow the buffer dynamically as data arrives.</p>
<pre><code>Initial state:
    buffer = NULL
    total = 0

After read 1 (5 bytes):
    buffer → [H][e][l][l][o][\0]
    total = 5

After read 2 (6 bytes):
    buffer → [H][e][l][l][o][ ][W][o][r][l][d][\0]
    total = 11
</code></pre>
<h3>Visual Flow</h3>
<pre><code>┌─────────┐
│  stdin  │
└────┬────┘
     │
     ▼ read() returns N bytes
┌─────────┐
│  temp   │ ← Fixed size buffer (BUFFER_SIZE)
│ [N bytes]│
└────┬────┘
     │
     ▼ realloc() grows result buffer
┌─────────────────────────────────┐
│           result                │
│ [previous data][new N bytes][\0]│
└─────────────────────────────────┘
     │
     ▼ repeat until EOF
</code></pre>
<hr>
<h2>Phase 2: Filtering</h2>
<h3>The Algorithm</h3>
<pre><code>For each position i in buffer:
    1. Compare buffer[i...] with pattern
    2. If match found:
       - Output '*' repeated pattern_len times
       - Skip ahead by pattern_len
    3. If no match:
       - Output buffer[i]
       - Move to next character
</code></pre>
<h3>Step-by-Step Example</h3>
<pre><code>Input:   "abcdefabc"
Pattern: "abc"
Stars:   "***"

Position 0: "abcdefabc"
            ↑
            Compare "abc" with pattern "abc" → MATCH!
            Output: "***"
            Skip to position 3

Position 3: "abcdefabc"
               ↑
            Compare "def" with pattern "abc" → No match
            Output: "d"
            Move to position 4

Position 4: "abcdefabc"
                ↑
            Compare "efa" with pattern "abc" → No match
            Output: "e"
            Move to position 5

Position 5: "abcdefabc"
                 ↑
            Compare "fab" with pattern "abc" → No match
            Output: "f"
            Move to position 6

Position 6: "abcdefabc"
                  ↑
            Compare "abc" with pattern "abc" → MATCH!
            Output: "***"
            Skip to position 9

Position 9: End of string

Final output: "***def***"
</code></pre>
<hr>
<h2>Pattern Matching Logic</h2>
<h3>Character-by-Character Comparison</h3>
<pre><code class="language-c">j = 0;
while (target[j] &amp;&amp; buffer[i + j] == target[j])
    j++;
</code></pre>
<p>This loop:</p>
<ol>
<li>Starts at position 0 of pattern</li>
<li>Compares each character</li>
<li>Stops when: mismatch OR end of pattern</li>
</ol>
<h3>Match Detection</h3>
<pre><code class="language-c">if (j == target_len)
    // Full match found!
</code></pre>
<p>If <code>j</code> equals pattern length, we matched every character.</p>
<h3>Visual: Match vs No Match</h3>
<pre><code>Pattern: "abc" (length 3)

MATCH:
    buffer[i]:   [a][b][c][d]
    pattern:     [a][b][c]
                  ✓  ✓  ✓
    j reaches 3 (== target_len) → MATCH!

NO MATCH:
    buffer[i]:   [a][b][x][d]
    pattern:     [a][b][c]
                  ✓  ✓  ✗
    j stops at 2 (!= target_len) → NO MATCH
</code></pre>
<hr>
<h2>Handling Overlapping Patterns</h2>
<h3>Example: Pattern "aa" in "aaaa"</h3>
<pre><code>Input:   "aaaa"
Pattern: "aa"

Position 0: "aaaa"
            ↑↑
            Match! Output "**", skip to position 2

Position 2: "aaaa"
              ↑↑
            Match! Output "**", skip to position 4

Position 4: End of string

Output: "****"
</code></pre>
<h3>Non-Overlapping Behavior</h3>
<p>The algorithm replaces <strong>non-overlapping</strong> occurrences from left to right, matching <code>sed</code> behavior.</p>
<pre><code>Input:   "aaa"
Pattern: "aa"

Position 0: Match "aa", output "**", skip to 2
Position 2: Only "a" left, no match, output "a"

Output: "**a"
</code></pre>
<hr>
<h2>Complexity Analysis</h2>

Operation | Complexity
-- | --
Reading input | O(n) where n = input size
Pattern matching | O(n × m) where m = pattern length
Overall | O(n × m)


<hr>
<h2>Flowchart</h2>
<pre><code>                    ┌─────────────┐
                    │   Start     │
                    └──────┬──────┘
                           │
                           ▼
                    ┌─────────────┐
                    │ i = 0       │
                    └──────┬──────┘
                           │
                           ▼
                    ┌─────────────┐     NO
                    │ buffer[i]?  │──────────→ END
                    └──────┬──────┘
                           │ YES
                           ▼
                    ┌─────────────┐
                    │ Compare     │
                    │ pattern     │
                    └──────┬──────┘
                           │
               ┌───────────┴───────────┐
               │                       │
          MATCH│                       │NO MATCH
               ▼                       ▼
        ┌─────────────┐         ┌─────────────┐
        │ Output      │         │ Output      │
        │ stars       │         │ buffer[i]   │
        └──────┬──────┘         └──────┬──────┘
               │                       │
               ▼                       ▼
        ┌─────────────┐         ┌─────────────┐
        │ i += len    │         │ i += 1      │
        └──────┬──────┘         └──────┬──────┘
               │                       │
               └───────────┬───────────┘
                           │
                           └──────→ (back to buffer[i]?)
</code></pre>
<hr>
<h2>Next: <a href="https://claude.ai/chat/Functions">Functions</a></h2></body></html># Algorithm

This page explains the algorithm used in the filter program.

## Overview

The program uses a **two-phase approach**:

1. **Read Phase**: Collect all input into memory
2. **Filter Phase**: Scan and replace patterns

---

## Phase 1: Reading Input

### The Challenge

We don't know how much data will come from stdin. The `read()` system call returns variable amounts of data.

### The Solution

Use `realloc()` to grow the buffer dynamically as data arrives.

```
Initial state:
    buffer = NULL
    total = 0

After read 1 (5 bytes):
    buffer → [H][e][l][l][o][\0]
    total = 5

After read 2 (6 bytes):
    buffer → [H][e][l][l][o][ ][W][o][r][l][d][\0]
    total = 11
```

### Visual Flow

```
┌─────────┐
│  stdin  │
└────┬────┘
     │
     ▼ read() returns N bytes
┌─────────┐
│  temp   │ ← Fixed size buffer (BUFFER_SIZE)
│ [N bytes]│
└────┬────┘
     │
     ▼ realloc() grows result buffer
┌─────────────────────────────────┐
│           result                │
│ [previous data][new N bytes][\0]│
└─────────────────────────────────┘
     │
     ▼ repeat until EOF
```

---

## Phase 2: Filtering

### The Algorithm

```
For each position i in buffer:
    1. Compare buffer[i...] with pattern
    2. If match found:
       - Output '*' repeated pattern_len times
       - Skip ahead by pattern_len
    3. If no match:
       - Output buffer[i]
       - Move to next character
```

### Step-by-Step Example

```
Input:   "abcdefabc"
Pattern: "abc"
Stars:   "***"

Position 0: "abcdefabc"
            ↑
            Compare "abc" with pattern "abc" → MATCH!
            Output: "***"
            Skip to position 3

Position 3: "abcdefabc"
               ↑
            Compare "def" with pattern "abc" → No match
            Output: "d"
            Move to position 4

Position 4: "abcdefabc"
                ↑
            Compare "efa" with pattern "abc" → No match
            Output: "e"
            Move to position 5

Position 5: "abcdefabc"
                 ↑
            Compare "fab" with pattern "abc" → No match
            Output: "f"
            Move to position 6

Position 6: "abcdefabc"
                  ↑
            Compare "abc" with pattern "abc" → MATCH!
            Output: "***"
            Skip to position 9

Position 9: End of string

Final output: "***def***"
```

---

## Pattern Matching Logic

### Character-by-Character Comparison

```c
j = 0;
while (target[j] && buffer[i + j] == target[j])
    j++;
```

This loop:
1. Starts at position 0 of pattern
2. Compares each character
3. Stops when: mismatch OR end of pattern

### Match Detection

```c
if (j == target_len)
    // Full match found!
```

If `j` equals pattern length, we matched every character.

### Visual: Match vs No Match

```
Pattern: "abc" (length 3)

MATCH:
    buffer[i]:   [a][b][c][d]
    pattern:     [a][b][c]
                  ✓  ✓  ✓
    j reaches 3 (== target_len) → MATCH!

NO MATCH:
    buffer[i]:   [a][b][x][d]
    pattern:     [a][b][c]
                  ✓  ✓  ✗
    j stops at 2 (!= target_len) → NO MATCH
```

---

## Handling Overlapping Patterns

### Example: Pattern "aa" in "aaaa"

```
Input:   "aaaa"
Pattern: "aa"

Position 0: "aaaa"
            ↑↑
            Match! Output "**", skip to position 2

Position 2: "aaaa"
              ↑↑
            Match! Output "**", skip to position 4

Position 4: End of string

Output: "****"
```

### Non-Overlapping Behavior

The algorithm replaces **non-overlapping** occurrences from left to right, matching `sed` behavior.

```
Input:   "aaa"
Pattern: "aa"

Position 0: Match "aa", output "**", skip to 2
Position 2: Only "a" left, no match, output "a"

Output: "**a"
```

---

## Complexity Analysis

| Operation | Complexity |
|-----------|------------|
| Reading input | O(n) where n = input size |
| Pattern matching | O(n × m) where m = pattern length |
| Overall | O(n × m) |

---

## Edge Cases

| Case | Handling |
|------|----------|
| Empty input | Nothing to process, output nothing |
| Pattern not found | Output original text |
| Pattern at start | Replace immediately |
| Pattern at end | Replace and stop |
| Multiple consecutive matches | Replace each one |
| Pattern longer than input | No match possible |

---

## Flowchart

```
                    ┌─────────────┐
                    │   Start     │
                    └──────┬──────┘
                           │
                           ▼
                    ┌─────────────┐
                    │ i = 0       │
                    └──────┬──────┘
                           │
                           ▼
                    ┌─────────────┐     NO
                    │ buffer[i]?  │──────────→ END
                    └──────┬──────┘
                           │ YES
                           ▼
                    ┌─────────────┐
                    │ Compare     │
                    │ pattern     │
                    └──────┬──────┘
                           │
               ┌───────────┴───────────┐
               │                       │
          MATCH│                       │NO MATCH
               ▼                       ▼
        ┌─────────────┐         ┌─────────────┐
        │ Output      │         │ Output      │
        │ stars       │         │ buffer[i]   │
        └──────┬──────┘         └──────┬──────┘
               │                       │
               ▼                       ▼
        ┌─────────────┐         ┌─────────────┐
        │ i += len    │         │ i += 1      │
        └──────┬──────┘         └──────┬──────┘
               │                       │
               └───────────┬───────────┘
                           │
                           └──────→ (back to buffer[i]?)
```

---

## Next: [[Functions](https://github.com/MajidRezaei42/ExamR3_filter/wiki/Functions)](Functions)