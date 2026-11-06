<h1>Selah Plugin API Documentation</h1>
<p>Welcome to the Selah Plugin API! Plugins are executable JavaScript files that extend the app—from adding sidebar views to rendering interactive custom blocks inside your notes.</p>

<blockquote>
  <p><strong>⚠️ Security Note:</strong> Plugins run with full access to the app environment. Only install plugins from authors you trust.</p>
</blockquote>

<hr>

<h2>🚀 Getting Started</h2>
<p>A plugin is simply a folder containing a <code>manifest.json</code> and an <code>index.js</code>.</p>

<pre><code class="language-text">&lt;vault&gt;/.plugins/my-plugin/
├── manifest.json
├── index.js
└── data/           &lt;-- Automatically created by Selah for your storage</code></pre>

<h3>manifest.json</h3>
<pre><code class="language-json">{
  "id": "my-plugin",
  "name": "My Plugin",
  "version": "1.0.0",
  "description": "What this plugin does",
  "author": "Your Name",
  "icon": "✨"
}</code></pre>
<p><em>The <code>id</code> must be alphanumeric with dashes/underscores (no spaces).</em></p>

<hr>

<h2>🧩 Custom Blocks (The Powerhouse)</h2>
<p>Plugins can create fully interactive React components that live directly inside <code>.selah</code> notes (like a Kanban board, a timer, or a stat tracker).</p>

<pre><code class="language-javascript">selah.registerBlockSpec({
    type: "my-custom-block",
    propSchema: { data: { default: "{}" } },
    
    // 1. How to save the block to the note file
    toExternalHTML: (props) =&gt; {
        const div = document.createElement("div");
        div.setAttribute("data-my-block", props.block.props.data);
        return div;
    },
    
    // 2. How to load the block when the note is opened
    parse: (element) =&gt; {
        if (element.hasAttribute("data-my-block")) {
            return { data: element.getAttribute("data-my-block") };
        }
        return undefined;
    },
    
    // 3. How to render it (Receives React and createPortal!)
    render: (props, React, createPortal) =&gt; {
        const { block, editor } = props;
        
        return React.createElement("div", {
            className: "bg-[var(--c-surface)] p-4 rounded-xl border border-[var(--c-border)]"
        }, [
            React.createElement("h3", { key: "title" }, "My Block"),
            React.createElement("button", { 
                key: "btn",
                onClick: () =&gt; {
                    // Update block data natively!
                    editor.updateBlock(block, { props: { data: JSON.stringify({ clicked: true }) } });
                }
            }, "Click me")
        ]);
    }
});</code></pre>

<hr>

<h2>🎨 UI &amp; Theme Utilities</h2>
<p>Selah passes you the exact React components used in the core app so your plugins look native.</p>

<h3>The Emoji Picker</h3>
<pre><code class="language-javascript">// In your render function:
const [showPicker, setShowPicker] = React.useState(false);

React.createElement("button", { onClick: () =&gt; setShowPicker(true) }, "Pick Emoji"),
showPicker &amp;&amp; createPortal(
    React.createElement(selah.EmojiPicker, {
        theme: selah.currentEmojiTheme(),
        onEmojiClick: (emojiData) =&gt; {
            console.log("Picked:", emojiData.emoji);
            setShowPicker(false);
        }
    }),
    document.body
)</code></pre>

<h3>CSS Variables</h3>
<p>Always use these variables instead of hardcoded colors so your plugin works in Light and Dark mode:</p>
<ul>
  <li><code>var(--c-bg)</code> - Main background</li>
  <li><code>var(--c-surface)</code> - Panel/Card background</li>
  <li><code>var(--c-border)</code> - Borders</li>
  <li><code>var(--c-text)</code> - Primary text</li>
  <li><code>var(--c-text-muted)</code> - Dimmer text</li>
  <li><code>var(--c-accent)</code> - Accent color (usually blue)</li>
</ul>

<hr>

<h2>📂 File System &amp; Data</h2>

<h3>Sandboxed Storage (<code>ctx.fs</code>)</h3>
<p>Plugins have a private folder in <code>&lt;plugin&gt;/data/</code> for storing JSON, images, etc.</p>
<pre><code class="language-javascript">await selah.fs.writeText("config.json", "Hello");
const text = await selah.fs.readText("config.json");
await selah.fs.remove("old.txt"); // Moves to system trash</code></pre>

<h3>Vault Access (Read-Only)</h3>
<p>Plugins can read notes across the entire vault (perfect for dashboards). Note: They cannot <em>write</em> to vault notes without user interaction.</p>
<pre><code class="language-javascript">// List files in a directory
const files = await selah.listVaultDir(ctx.vaultPath);

// Read the text of a note
const rawText = await selah.readVaultText("/path/to/note.selah");</code></pre>

<h3>Settings API</h3>
<pre><code class="language-javascript">selah.settings.set("theme", "dark");
const theme = selah.settings.get("theme", "light");</code></pre>

<hr>

<h2>🏠 Home Screen &amp; Sidebar Integrations</h2>

<pre><code class="language-javascript">// 1. Add a new view to the Sidebar
selah.registerCategoryType({
    id: "my-view", label: "My View", icon: "🚀",
    render(container, ctx) {
        container.innerHTML = `&lt;h1&gt;Hello&lt;/h1&gt;`;
    }
});

// 2. Add a widget to the Home Screen
selah.registerHomeWidget({
    id: "my-widget", label: "My Widget", icon: "📊",
    slot: "above-verse", // header | above-shortcuts | below-shortcuts | above-verse
    render(container, ctx) {
        container.textContent = "You have 3 tasks today!";
    }
});

// 3. Add a Slash Command inside the Editor
selah.registerSlashItem({
    title: "Insert Template",
    icon: "📝",
    aliases: ["tpl"],
    markdown: "## Heading\n\n- [ ] Task",
});</code></pre>