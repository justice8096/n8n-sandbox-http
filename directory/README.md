# n8n Sandbox HTTP

A Claude skill for calling an API from an n8n Code node.

In a Code node, axios crashes, and `fetch` and the `URL` constructor are missing. This skill tells Claude why, and gives it a small helper that uses only Node's built-in `http` and `https` modules. Claude writes that helper into your node.

It is a set of instructions for Claude. It holds no program and loads no package.

This is an independent project. It is not affiliated with or endorsed by n8n.

## How to use it

Ask Claude, for example: "my n8n Code node needs to POST JSON to my API, and axios crashes".

Claude then:

1. Checks that your n8n allows the built-in `http` and `https` modules.
2. Writes the helper and your request into the node.
3. Asks you to run it once and report any error.

## Limits

- JSON bodies only, no file upload.
- Redirects are not followed.
- Claude cannot run your n8n. You test the node.

## Data and privacy

- The skill collects nothing and sends nothing.
- Claude writes code that calls the addresses you name. Claude does not make those calls itself.
- Keep tokens in n8n credentials or environment variables, not in the node's code.
- Your Claude conversation is covered by Anthropic's privacy policy: https://www.anthropic.com/legal/privacy

## Licence

CC0-1.0. See `LICENSE`.
