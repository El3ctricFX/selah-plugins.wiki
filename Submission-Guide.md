<h1>Submitting a Plugin</h1>
<p>We use a strict, commit-pinned, hash-verified registry to keep users safe. The easiest way to install plugins is directly inside Selah via the <strong>Community Plugins</strong> tab. If you have built a plugin and want it listed, follow these steps.</p>

<h2>1. Publish your Plugin</h2>
<p>Publish your plugin in a public GitHub repository. It can be a dedicated repo, or a folder inside a monorepo (e.g., <code>my-plugins/daily-stats</code>).</p>
<p>Make sure your repo contains a valid <code>manifest.json</code> and <code>index.js</code>.</p>

<h2>2. Get the Commit SHA</h2>
<p>The registry locks plugins to an exact commit so that code cannot be silently updated by the author. Run this in your plugin's repository to get the full 40-character SHA:</p>
<pre><code class="language-bash">git rev-parse HEAD</code></pre>

<h2>3. Generate the Hash File</h2>
<p>Fork the <a href="https://github.com/El3ctricFX/selah-plugins">selah-plugins</a> repository, clone it locally, and run our hash script.</p>
<ul>
  <li>If your plugin is in its own dedicated repo: 
    <pre><code class="language-bash">node scripts/hash.mjs owner/repo &lt;commit-sha&gt;</code></pre>
  </li>
  <li>If your plugin is a folder inside a monorepo: 
    <pre><code class="language-bash">node scripts/hash.mjs owner/repo &lt;commit-sha&gt; &lt;folder-name&gt;</code></pre>
  </li>
</ul>
<p>This will output a JSON object containing the URLs, commit, and SHA-256 hashes of your files.</p>

<h2>4. Open a Pull Request</h2>
<p>Save the output from the script as <code>plugins/&lt;your-plugin-id&gt;.json</code> in the registry repo. Commit this file to a new branch and open a Pull Request.</p>

<h2>5. The Review Process</h2>
<ul>
  <li>Our CI will automatically download your files at that exact commit, verify the hashes, and run security checks.</li>
  <li>A human maintainer will review the code to ensure it is safe and well-intentioned.</li>
  <li>Once merged, the registry is rebuilt, and your plugin will appear inside Selah within minutes.</li>
</ul>

<h2>Updating a Plugin</h2>
<p>To update your plugin, push your changes to GitHub, get the new commit SHA, and open a new Pull Request to update your <code>plugins/&lt;id&gt;.json</code> file with the new hashes and commit. Users are never moved to new code without a reviewed PR.</p>