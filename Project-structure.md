<html><head></head><body></p><hr><h1>🔹 1. Root Level (Important Files)</h1><h3>📄 <code inline="">Program.cs</code></h3><p>👉 <strong>Main entry point of your app</strong></p><ul><li><p>App starts here</p></li><li><p>You configure:</p><ul><li><p>Services (DI)</p></li><li><p>Middleware</p></li><li><p>Routes / APIs</p></li></ul></li></ul><p>Example:</p><pre><code class="language-csharp">var builder = WebApplication.CreateBuilder(args);

var app = builder.Build();

app.MapGet("/", () =&gt; "Hello World");

app.Run();
</code></pre><p>👉 Think: <strong>“brain of the app”</strong></p><hr><h3>📄 <code inline="">GameStore.csproj</code></h3><p>👉 <strong>Project configuration file</strong></p><ul><li><p>Defines:</p><ul><li><p>.NET version (<code inline="">net10.0</code>)</p></li><li><p>Dependencies (NuGet packages)</p></li><li><p>Build settings</p></li></ul></li></ul><p>Example:</p><pre><code class="language-xml">&lt;TargetFramework&gt;net10.0&lt;/TargetFramework&gt;
</code></pre><p>👉 Think: <strong>“what this project needs to run”</strong></p><hr><h3>📄 <code inline="">appsettings.json</code></h3><p>👉 <strong>Main configuration file</strong></p><ul><li><p>Stores:</p><ul><li><p>DB connection strings</p></li><li><p>API keys</p></li><li><p>App settings</p></li></ul></li></ul><p>Example:</p><pre><code class="language-json">{
  "ConnectionStrings": {
    "Default": "Server=...;"
  }
}
</code></pre><hr><h3>📄 <code inline="">appsettings.Development.json</code></h3><p>👉 <strong>Environment-specific config</strong></p><ul><li><p>Overrides <code inline="">appsettings.json</code> when in <strong>Development</strong></p></li><li><p>Used for:</p><ul><li><p>Debug configs</p></li><li><p>Local DB</p></li></ul></li></ul><p>👉 Think:<br><code inline="">appsettings.json</code> = global<br><code inline="">appsettings.Development.json</code> = local dev override</p><hr><h1>🔹 2. Properties Folder</h1><h3>📁 <code inline="">Properties/launchSettings.json</code></h3><p>👉 Controls how the app runs locally</p><ul><li><p>Defines:</p><ul><li><p>Port number</p></li><li><p>Environment (Development)</p></li><li><p>Launch URL</p></li></ul></li></ul><p>Example:</p><pre><code class="language-json">"applicationUrl": "https://localhost:5001"
</code></pre><p>👉 Think: <strong>“how Visual Studio runs your app”</strong></p><hr><h1>🔹 3. bin Folder (❌ Not important to edit)</h1><h3>📁 <code inline="">bin/Debug/net10.0/</code></h3><p>👉 <strong>Compiled output</strong></p><p>Contains:</p><ul><li><p><code inline="">GameStore.dll</code> → your compiled app</p></li><li><p><code inline="">GameStore.exe</code> → executable</p></li><li><p><code inline="">.json</code> → runtime configs</p></li></ul><p>👉 Think:<br><strong>“final product after build”</strong></p><p>⚠️ You NEVER edit this manually.</p><hr><h1>🔹 4. obj Folder (❌ Internal build stuff)</h1><h3>📁 <code inline="">obj/</code></h3><p>👉 Temporary build files used by .NET</p><p>Contains:</p><ul><li><p>Intermediate compiled code</p></li><li><p>Cache files</p></li><li><p>Generated files</p></li></ul><p>Important ones:</p><ul><li><p><code inline="">project.assets.json</code> → NuGet dependency info</p></li><li><p><code inline="">GameStore.GlobalUsings.g.cs</code> → auto-generated using statements</p></li></ul><p>👉 Think:<br><strong>“compiler working folder”</strong></p><p>⚠️ Never touch this.</p><hr><h1>🔹 5. Hidden but Important Concepts</h1><p>Even if not visible, your project uses:</p><h3>✔️ Dependency Injection (DI)</h3><p>Configured in <code inline="">Program.cs</code></p><h3>✔️ Middleware Pipeline</h3><p>Also in <code inline="">Program.cs</code></p><pre><code class="language-csharp">app.UseRouting();
</code></pre><hr><h1>🔥 What You REALLY Need to Know (Interview Level)</h1><p>Focus only on these:</p>
File | Why important
-- | --
Program.cs | App startup + logic
appsettings.json | Configuration
launchSettings.json | Local run config
.csproj | Dependencies + framework

<p>Ignore:</p><ul><li><p><code inline="">bin</code></p></li><li><p><code inline="">obj</code></p></li></ul><hr><h1>🧠 Simple Memory Trick</h1><pre><code>Program.cs        → Runs the app
appsettings.json  → Config
.csproj           → Dependencies
launchSettings    → How it runs locally
bin/obj           → Ignore
</code></pre><hr></body></html>