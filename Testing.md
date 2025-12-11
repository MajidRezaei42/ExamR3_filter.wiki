<html><head></head><body><h1>Testing</h1>
<p>Comprehensive test cases for the filter program.</p>
<hr>
<h2>Quick Test Commands</h2>
<pre><code class="language-bash"># Compile
gcc -Wall -Wextra -Werror -o filter filter.c

# Run basic tests
echo 'abcdefaaaabcdeabcabcdabc' | ./filter abc | cat -e
echo 'ababcabababc' | ./filter ababc | cat -e
</code></pre>
<hr>
<h2>Test Cases from Assignment</h2>
<h3>Test 1: Basic Replacement</h3>
<pre><code class="language-bash">$ echo 'abcdefaaaabcdeabcabcdabc' | ./filter abc | cat -e
***defaaa***de******d***$
</code></pre>
<h3>Test 2: Overlapping Pattern</h3>
<pre><code class="language-bash">$ echo 'ababcabababc' | ./filter ababc | cat -e
*****ab*****$
</code></pre>
<hr>
<h2>Additional Test Cases</h2>
<h3>Argument Validation</h3>

Test | Command | Expected Exit Code
-- | -- | --
No arguments | ./filter; echo $? | 1
Empty argument | ./filter ""; echo $? | 1
Multiple arguments | ./filter a b; echo $? | 1
Valid argument | echo "test" \| ./filter t; echo $? | 0


<p>All tests should pass before submission!</p>
<hr>
<h2>Back to: <a href="https://claude.ai/chat/Home">Home</a></h2></body></html># Testing

Comprehensive test cases for the filter program.

---

## Quick Test Commands

```bash
# Compile
gcc -Wall -Wextra -Werror -o filter filter.c

# Run basic tests
echo 'abcdefaaaabcdeabcabcdabc' | ./filter abc | cat -e
echo 'ababcabababc' | ./filter ababc | cat -e
```

---

## Test Cases from Assignment

### Test 1: Basic Replacement

```bash
$ echo 'abcdefaaaabcdeabcabcdabc' | ./filter abc | cat -e
***defaaa***de******d***$
```

### Test 2: Overlapping Pattern

```bash
$ echo 'ababcabababc' | ./filter ababc | cat -e
*****ab*****$
```

---

## Additional Test Cases

### Argument Validation

| Test | Command | Expected Exit Code |
|------|---------|-------------------|
| No arguments | `./filter; echo $?` | 1 |
| Empty argument | `./filter ""; echo $?` | 1 |
| Multiple arguments | `./filter a b; echo $?` | 1 |
| Valid argument | `echo "test" \| ./filter t; echo $?` | 0 |

```bash
# Test no arguments
./filter
echo "Exit code: $?"  # Should be 1

# Test empty argument
./filter ""
echo "Exit code: $?"  # Should be 1

# Test multiple arguments
./filter abc def
echo "Exit code: $?"  # Should be 1
```

---

### Pattern Positions

#### Pattern at Start

```bash
$ echo 'abcdef' | ./filter abc | cat -e
***def$
```

#### Pattern at End

```bash
$ echo 'defabc' | ./filter abc | cat -e
def***$
```

#### Pattern in Middle

```bash
$ echo 'xxabcxx' | ./filter abc | cat -e
xx***xx$
```

#### Multiple Occurrences

```bash
$ echo 'abcabcabc' | ./filter abc | cat -e
*********$
```

---

### Edge Cases

#### No Match Found

```bash
$ echo 'hello world' | ./filter xyz | cat -e
hello world$
```

#### Single Character Pattern

```bash
$ echo 'aaa' | ./filter a | cat -e
***$
```

#### Pattern Same as Input

```bash
$ echo 'abc' | ./filter abc | cat -e
***$
```

#### Pattern Longer Than Input

```bash
$ echo 'ab' | ./filter abc | cat -e
ab$
```

#### Empty Input

```bash
$ echo -n '' | ./filter abc | cat -e
$
```

---

### Special Characters

#### Spaces in Input

```bash
$ echo 'hello world hello' | ./filter hello | cat -e
***** world *****$
```

#### Newlines in Input

```bash
$ printf 'abc\nabc\nabc' | ./filter abc | cat -e
***$
***$
***$
```

#### Tabs in Input

```bash
$ printf 'abc\tabc' | ./filter abc | cat -e
***^I***$
```

---

### Comparison with sed

The filter program should behave identically to sed:

```bash
# Test with filter
echo 'test string test' | ./filter test > filter_out.txt

# Test with sed
echo 'test string test' | sed 's/test/****/g' > sed_out.txt

# Compare
diff filter_out.txt sed_out.txt && echo "PASS" || echo "FAIL"
```

---

## Stress Tests

### Large Input

```bash
# Generate large input
python3 -c "print('abc' * 10000)" | ./filter abc | wc -c
# Expected: 30000 asterisks + 1 newline = 30001
```

### Long Pattern

```bash
$ echo 'helloworldhelloworld' | ./filter helloworld | cat -e
********************$
```

### Many Small Patterns

```bash
$ echo 'aaaaaaaaaa' | ./filter a | cat -e
**********$
```

---

## Test Script

Save this as `test_filter.sh`:

```bash
#!/bin/bash

PASS=0
FAIL=0

test_filter() {
    input="$1"
    pattern="$2"
    expected="$3"
    
    result=$(echo "$input" | ./filter "$pattern")
    
    if [ "$result" = "$expected" ]; then
        echo "✓ PASS: '$input' | filter '$pattern'"
        ((PASS++))
    else
        echo "✗ FAIL: '$input' | filter '$pattern'"
        echo "  Expected: '$expected'"
        echo "  Got:      '$result'"
        ((FAIL++))
    fi
}

echo "=== Running Filter Tests ==="
echo

# Basic tests
test_filter "abcdefaaaabcdeabcabcdabc" "abc" "***defaaa***de******d***"
test_filter "ababcabababc" "ababc" "*****ab*****"

# Position tests
test_filter "abcdef" "abc" "***def"
test_filter "defabc" "abc" "def***"
test_filter "xxabcxx" "abc" "xx***xx"

# Edge cases
test_filter "hello world" "xyz" "hello world"
test_filter "aaa" "a" "***"
test_filter "abc" "abc" "***"
test_filter "ab" "abc" "ab"

# Multiple occurrences
test_filter "abcabcabc" "abc" "*********"
test_filter "hello world hello" "hello" "***** world *****"

echo
echo "=== Results ==="
echo "Passed: $PASS"
echo "Failed: $FAIL"

if [ $FAIL -eq 0 ]; then
    echo "All tests passed! ✓"
    exit 0
else
    echo "Some tests failed! ✗"
    exit 1
fi
```

### Run Tests

```bash
chmod +x test_filter.sh
./test_filter.sh
```

---

## Memory Testing

### With Valgrind

```bash
echo 'test abc test' | valgrind --leak-check=full ./filter abc
```

Expected output should show:
```
All heap blocks were freed -- no leaks are possible
```

### Check for Memory Errors

```bash
echo 'abc' | valgrind --track-origins=yes ./filter abc
```

---

## Error Handling Tests

### Simulate Read Error

```bash
# Close stdin
./filter abc <&-
echo "Exit code: $?"  # Should be 1
# Should print "Error: Bad file descriptor"
```

---

## Summary

| Category | Test Count |
|----------|------------|
| Argument validation | 4 |
| Pattern positions | 4 |
| Edge cases | 5 |
| Special characters | 3 |
| Stress tests | 3 |
| **Total** | **19+** |

All tests should pass before submission!

---

## Back to: [[Home](https://claude.ai/chat/Home)](Home)