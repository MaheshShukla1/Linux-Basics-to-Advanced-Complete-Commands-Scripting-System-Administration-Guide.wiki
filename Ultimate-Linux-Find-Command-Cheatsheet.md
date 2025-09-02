<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Ultimate Linux Find Command Cheatsheet</h1>
<h1>📂 Find Command in Linux: World-Class Cheatsheet</h1>
<h2>🚀 Introduction</h2>
<p>The <strong><code inline="">find</code> command</strong> is a powerful Linux utility to search files and directories based on <strong>name, type, size, permissions, modification time, and content</strong>.<br>
It can also <strong>take actions</strong> on search results like deleting, moving, or executing commands.</p>
<hr>
<h2>🛠 Syntax</h2>
<pre><code class="language-bash">find [path] [options] [expression]
</code></pre>
<ul>
<li>
<p><strong>path</strong> → Starting point (<code inline="">.</code> = current directory, <code inline="">/</code> = root, or any path).</p>
</li>
<li>
<p><strong>options</strong> → Filters, depth control, etc.</p>
</li>
<li>
<p><strong>expression</strong> → Criteria for file selection (<code inline="">-name</code>, <code inline="">-type</code>, <code inline="">-size</code>, etc.).</p>
</li>
</ul>
<p>📌 Example:</p>
<pre><code class="language-bash">find /home/user -type f -name "*.txt"
</code></pre>
<p>Finds all <code inline="">.txt</code> files in <code inline="">/home/user</code>.</p>
<hr>
<h2>📋 Common Options</h2>

Option | Description | Example
-- | -- | --
-name pattern | Search by file name (case-sensitive) | find . -name "file.txt"
-iname pattern | Case-insensitive search | find . -iname "file.TXT"
-type f/d/l | File type: f=file, d=directory, l=symlink | find . -type d
-size [+/-]n | File size search (+ larger, - smaller, k/M/G) | find . -size +10M
-mtime n | Modified n days ago | find . -mtime -7
-perm mode | File permissions | find . -perm 644
-user name | Files owned by a user | find / -user root
-empty | Empty files/directories | find . -empty
-maxdepth n | Limit search depth | find . -maxdepth 1 -type f
-mindepth n | Minimum search depth | find . -mindepth 2 -type f
-exec cmd {} \; | Execute a command per file | find . -name "*.log" -exec rm {} \;
-exec cmd {} + | Execute command in batch | find . -name "*.log" -exec rm {} +
-delete | Delete matching files (⚠️) | find . -name "*.tmp" -delete


<hr>
<h2>🎯 Practical Examples</h2>
<pre><code class="language-bash">find ./GFG -name "sample.txt"
</code></pre>
<p>Finds <code inline="">sample.txt</code> in the <code inline="">GFG</code> directory.</p>
<pre><code class="language-bash">find ./GFG -name "*.txt"
</code></pre>
<p>Finds all <code inline="">.txt</code> files.<br>
💡 <strong>Tip:</strong> Always quote <code inline="">*.txt</code> to prevent shell expansion.</p>
<pre><code class="language-bash">find ./GFG -name "sample.txt" -exec rm -i {} \;
</code></pre>
<p>Prompts before deleting each file.</p>
<pre><code class="language-bash">find ./GFG -empty
</code></pre>
<p>Lists empty files and directories.</p>
<pre><code class="language-bash">find ./GFG -perm 664
</code></pre>
<p>Finds files with <code inline="">664</code> permissions.</p>
<pre><code class="language-bash">find . -type d
</code></pre>
<p>Lists all directories recursively.</p>
<pre><code class="language-bash">find ./ -type f -name "*.txt" -exec grep "Geek" {} \;
</code></pre>
<p>Finds files containing "Geek".</p>
<pre><code class="language-bash">find /path/to/search -mtime -7
</code></pre>
<p>Files modified in the last 7 days.</p>
<pre><code class="language-bash">find . -type f -exec grep -l "pattern" {} \;
</code></pre>
<p>Shows filenames containing "pattern".</p>
<hr>
<h2>🗂 Decision Tree (ASCII)</h2>
<pre><code>Start Searching
       |
       v
   [Specify Path] ----------------------.
       |                                |
       v                                v
   Current Dir (.)                  Any Dir (/path)
       |
       v
   [Choose File Type]
       |
       |-- f (regular file)
       |-- d (directory)
       |-- l (symlink)
       |
       v
   [Add Criteria / Expression]
       |
       |-- -name "pattern"          --&gt; Search by exact name
       |-- -iname "pattern"         --&gt; Case-insensitive
       |-- -size [+/-]n             --&gt; Search by size
       |-- -mtime n                 --&gt; Search by modification time
       |-- -perm mode               --&gt; Search by permissions
       |-- -user username           --&gt; Search by owner
       |-- -empty                    --&gt; Empty files/dirs
       |
       v
   [Depth Control - Optional]
       |
       |-- -maxdepth n
       |-- -mindepth n
       |
       v
   [Action on Results]
       |
       |-- -print                     --&gt; Display file paths
       |-- -exec command {} \;        --&gt; Execute per file
       |-- -exec command {} +         --&gt; Execute in batch
       |-- -delete                    --&gt; Delete files
       |
       v
   [Advanced Combination]
       |
       |-- Combine with grep
       |   Example: find . -type f -exec grep -l "pattern" {} \;
       |
       v
   [End]
</code></pre>
<hr>
<h2>⚡ Common Mistakes</h2>
<p>❌ <code inline="">find . -name *.txt</code> → Use quotes: <code inline="">find . -name "*.txt"</code><br>
❌ Searching root <code inline="">/</code> without <code inline="">-maxdepth</code> → slow<br>
❌ Using <code inline="">-delete</code> without testing → risky</p>
<p>✔ Always test with <code inline="">-print</code> first!</p>
<hr>
<h2>🧩 Practice Exercises</h2>
<ol>
<li>
<p>Find all <strong>empty directories</strong> inside <code inline="">/var/log</code>.</p>
</li>
<li>
<p>Find files owned by <strong>root</strong> modified in the last 2 days.</p>
</li>
<li>
<p>Delete all files larger than <strong>100MB</strong> inside <code inline="">/tmp</code>.</p>
</li>
<li>
<p>List all <code inline="">.sh</code> files in the current directory (non-recursive).</p>
</li>
<li>
<p>Search for <code inline="">"TODO"</code> comments inside <code inline="">.py</code> files.</p>
</li>
</ol>
<hr>
<h2>💡 Pro Tips</h2>
<ul>
<li>
<p>Use <code inline="">-exec ... {} +</code> for batch execution (faster than <code inline="">\;</code>).</p>
</li>
<li>
<p>Combine with <code inline="">xargs</code> for performance:</p>
</li>
</ul>
<pre><code class="language-bash">find . -name "*.log" | xargs rm
</code></pre>
<ul>
<li>
<p>Use <code inline="">locate</code> for very fast searches (requires <code inline="">updatedb</code>).</p>
</li>
<li>
<p>Combine multiple criteria:</p>
</li>
</ul>
<pre><code class="language-bash">find . -type f -name "*.txt" -size +1M -mtime -7
</code></pre>
<hr>
<h2>📌 Interview Notes</h2>
<ul>
<li>
<p>Difference between <code inline="">find</code> and <code inline="">locate</code>?</p>
</li>
<li>
<p>How does <code inline="">find</code> handle case-insensitive search?</p>
</li>
<li>
<p>How to delete only empty files?</p>
</li>
<li>
<p>Which is faster: <code inline="">find</code> or <code inline="">grep -r</code> for content search?</p>
</li>
</ul>
</body>
</html>