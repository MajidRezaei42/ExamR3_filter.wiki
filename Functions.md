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
<h2>Next: <a href="https://github.com/MajidRezaei42/ExamR3_filter/wiki/Understanding-the-Code">Understanding the Code</a></h2></body></html>