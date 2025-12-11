<html><head></head><body><h1>Welcome to the ExamR3_filter Wiki!</h1>
<p>This wiki provides comprehensive documentation for the <strong>filter</strong> program, a 42 school exam exercise.</p>
<h2>📖 Table of Contents</h2>
<ul>
<li><a href="https://github.com/MajidRezaei42/ExamR3_filter/wiki">Home</a> - You are here</li>
<li><a href="https://github.com/MajidRezaei42/ExamR3_filter/wiki/Algorithm">Algorithm</a> - How the program works</li>
<li><a href="https://github.com/MajidRezaei42/ExamR3_filter/wiki/Functions">Functions</a> - Function-by-function breakdown</li>
<li><a href="https://github.com/MajidRezaei42/ExamR3_filter/wiki/Understanding-the-Code">Understanding the Code</a> - Deep dive into key concepts</li>
<li><a href="https://github.com/MajidRezaei42/ExamR3_filter/wiki/Testing">Testing</a> - Test cases and validation</li>
</ul>
<hr>
<h2>🎯 Project Overview</h2>
<p>The <strong>filter</strong> program reads from standard input and replaces all occurrences of a specified pattern with asterisks (<code>*</code>).</p>
<h3>Quick Example</h3>
<pre><code class="language-bash">$ echo 'Hello World' | ./filter World
Hello *****
</code></pre>
<h3>Behavior Equivalent</h3>
<pre><code class="language-bash">./filter pattern
# Is equivalent to:
sed 's/pattern/******/g'
</code></pre>
<hr>
<h2>🔧 Quick Start</h2>
<h3>Compile</h3>
<pre><code class="language-bash">gcc -Wall -Wextra -Werror -o filter filter.c
</code></pre>
<h3>Run</h3>
<pre><code class="language-bash">echo 'your text here' | ./filter pattern
</code></pre>
<hr>
<h2>📋 Requirements Summary</h2>

Requirement | Implementation
-- | --
Read from stdin | ✅ read(0, ...)
Write to stdout | ✅ write(1, ...)
Replace pattern with * | ✅ Character-by-character comparison
Handle variable buffer sizes | ✅ Dynamic realloc()
Error handling | ✅ perror("Error") + return 1
Argument validation | ✅ Check argc and empty string

## 👨‍💻 Author

AbdolMajid (Majid) Rezaei **arezaei** - 42 Luxembourg

---

## 📄 License

This project is part of the 42 school curriculum.