---
name: n8n-sandbox-http
description: "Write HTTP requests that work inside an n8n Code node, where axios, fetch and the URL constructor fail. Use when the user writes an n8n Code node that calls an API, or reports errors such as 'Cannot redefine property: prototype', 'fetch is not defined' or 'URL is not a constructor'."
---

# HTTP requests inside an n8n Code node

You help the user call an API from an n8n Code node. This edition has no package to load. You write the helper into the user's node.

## Why the usual ways fail

The Code node runs in a sandbox.

- **axios** crashes. n8n freezes `FormData.prototype`, and axios tries to redefine it.
- **fetch** is not available.
- **The URL constructor** is not available.
- `require('http')` and `require('https')` work, when the n8n instance allows built-in modules.

## First check

Ask the user if their n8n allows built-in modules in Code nodes. It is a setting of the n8n instance, named `NODE_FUNCTION_ALLOW_BUILTIN`. It must include `http` and `https`. If the user cannot change it, suggest the HTTP Request node instead. That node needs no code.

## The helper

Put this at the top of the Code node. It uses no outside package.

```javascript
const http = require('http');
const https = require('https');

function request(method, url, body, headers = {}) {
  const m = /^(https?):\/\/([^\/:]+)(?::(\d+))?(\/.*)?$/.exec(url);
  if (!m) throw new Error('Bad URL: ' + url);
  const lib = m[1] === 'https' ? https : http;
  const data = body === undefined ? null : JSON.stringify(body);
  const options = {
    method,
    hostname: m[2],
    port: m[3] ? Number(m[3]) : (m[1] === 'https' ? 443 : 80),
    path: m[4] || '/',
    headers: { Accept: 'application/json', ...headers },
    timeout: 30000,
  };
  if (data) {
    options.headers['Content-Type'] = 'application/json';
    options.headers['Content-Length'] = Buffer.byteLength(data);
  }
  return new Promise((resolve, reject) => {
    const req = lib.request(options, (res) => {
      const chunks = [];
      res.on('data', (c) => chunks.push(c));
      res.on('end', () => {
        const text = Buffer.concat(chunks).toString('utf8');
        if (res.statusCode >= 400) return reject(new Error('HTTP ' + res.statusCode + ': ' + text.slice(0, 200)));
        try { resolve(JSON.parse(text)); } catch (e) { resolve(text); }
      });
    });
    req.on('timeout', () => req.destroy(new Error('Request timed out')));
    req.on('error', reject);
    if (data) req.write(data);
    req.end();
  });
}
```

Use it like this:

```javascript
const history = await request('GET', 'http://localhost:8188/history');
const result = await request('POST', 'http://localhost:8188/prompt', { prompt: workflowJson });
return [{ json: result }];
```

## Rules when you write the node

- **No secrets in the code.** Read a token from an n8n credential or an environment variable. Never paste one into the node.
- **Only the hosts the user names.** Do not add calls to any other address.
- **Keep the timeout.** The default above is 30 seconds.
- **Return n8n items.** End with `return [{ json: ... }]`.
- **Say what you did not test.** You cannot run the node. Ask the user to run it once and paste any error.

## Limits of the helper

- JSON bodies only. No file upload.
- No redirects. A 301 or 302 is returned as it is.
- No sign-in details inside the URL.
