# Timestamp Flex

Timestamp Flex (the `timestamp-flex` repository) is a static browser tool that wraps the text you type (the built-in example is a claim, a canonical URL and a context line) whole in a SHA-256 hashed JSON `claim` record with a local `createdAt` time, and measures that record against the 4,096-byte Solana transaction v1 limit (legacy transactions cap at 1,232 bytes).

Open it at https://nirholas.github.io/timestamp-flex/. Everything runs in your browser: no server, no account, no analytics, no key custody.

It is not a trusted timestamp. `createdAt` comes from your browser clock, and the `blockTime` entry in `verification` is a fixed label: nothing is read from or written to Solana, and nothing is signed. What a third party can check on their own is the hash: given the exact text, anyone can recompute `contentHash` (see the FAQ). That shows the text matches the record, not when it was written.

## What it does

1. You edit a text box. Any text. The default is:

   ```
   Claim: I made this first.
   Canonical URL: https://example.com/artifact
   Context: permanent proof with a content digest.
   ```
2. **Generate payload** returns a JSON envelope with `protocol: "txv1-labs/1"`, `product`, `type` (`proof`), a `createdAt` timestamp, `contentHash` (SHA-256 of your trimmed input text, via Web Crypto), and your whole trimmed text as `claim` (so it appears in the JSON in plain form), plus `verification`, a fixed list of three labels (`contentHash`, `ownerSignature`, `blockTime`) that is the same for every input. Nothing is verified or looked up.
3. The meter shows the JSON's UTF-8 size, how many v1 transactions it would need (size plus a fixed 320-byte overhead allowance, in 4,096-byte units), and how many fewer that is than legacy (size plus 220 bytes, in 1,232-byte units). These are fixed heuristics, not a serialized transaction.
4. **Copy** puts the JSON on the clipboard. **Download** saves it as `timestamp-flex-payload.json`.
5. **Connect wallet** finds a Wallet Standard wallet, connects it, and labels the button with a shortened address and `v1` or `no v1`, from the `supportedTransactionVersions` of that wallet's `solana:signAndSendTransaction` feature. It never asks for a signature. With no wallet installed it prints "No Wallet Standard wallet detected" under the output.

It does not write to the chain, read a block time, obtain a trusted timestamp, sign, or send a transaction. The output is an artifact for you or another program to use.

## Run locally

Needs Node (CI runs 22) for the test and build, and Python 3 for the dev server.

```bash
git clone https://github.com/nirholas/timestamp-flex
cd timestamp-flex
npm test          # checks concept.json and app.js
npm run build     # copies index.html, app.js, styles.css, _headers into dist/
npm run dev       # python3 -m http.server 4173, then open http://localhost:4173
```

`npm run deploy` builds and runs `wrangler deploy` (Cloudflare Workers static assets, config in `wrangler.jsonc`); it needs an authenticated Wrangler and `npm install` for the dev dependency. The public copy above is served by GitHub Pages straight from the repository root.

## FAQ

### What is Timestamp Flex?

A single-page tool (`index.html`, `app.js`, `styles.css`, no dependencies) that stores your text in a hashed JSON `claim` record with a local timestamp and fixed verification labels, and shows how it sizes against Solana transaction v1.

### Is the timestamp verifiable?

No. `createdAt` is `new Date().toISOString()` from your own browser, so anyone with a different clock setting gets a different value, and nothing anchors it to a block. Only `contentHash` can be checked independently.

### How do I verify a record myself?

Hash the exact trimmed text: for the built-in example, `printf '%s' "$TEXT" | sha256sum` prints `79ab3c3cc1fed200f3d6b13670019dd037a0faa4426cc5ce87150cc1abf21f22`, the value after `sha256:` in `contentHash`. Any change to the text, including a space inside it, changes the hash.

### How compact is the record?

The built-in example produces about 430 bytes of pretty-printed JSON, and the meter adds a fixed 320-byte allowance. The JSON is indented with two spaces, so it is not the smallest possible encoding.

### Is the output deterministic?

The `contentHash` is: it is the SHA-256 of your trimmed input text, so the same text always gives the same hash. The JSON as a whole is not, because it includes a `createdAt` timestamp.

### What input format does it accept?

Free text. The whole trimmed text is stored as `claim`; nothing is parsed.

### How accurate is the size estimate?

It is a rule of thumb. The tool measures the JSON text and adds a fixed 320 bytes (v1) or 220 bytes (legacy) for signatures and overhead. Wallets can change a transaction after you build it, so treat the result as a rough check, not a guarantee.

### Does it sign or send anything?

No. Connect wallet only connects through Wallet Standard and reads which transaction versions the wallet supports. There is no signing or sending code in the repository.

### What is Solana transaction v1?

A transaction format specified in [SIMD-0385](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0385-transaction-v1.md): version byte 129 (`0x81`), up to 4,096 bytes (legacy: 1,232), up to 64 accounts, and no address lookup tables. This page's "0x81 discriminator" figure is that version byte.

### Can I use it in production?

Not as a sender. It is an unaudited prototype that stops at payload generation. See [docs/PRODUCT.md](docs/PRODUCT.md).

## License

MIT. See [LICENSE](LICENSE).

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/timestamp-flex&type=Date)](https://www.star-history.com/#nirholas/timestamp-flex&Date)

<!-- three.ws:growth -->
## Support the project

If timestamp-flex saves you time, **[star it on GitHub](https://github.com/nirholas/timestamp-flex)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=timestamp-flex%3A%20Hash%20a%20text%20claim%20with%20a%20local%20timestamp%20and%20a%20Solana%20v1%20byte%20meter&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Ftimestamp-flex) · [Share on Bluesky](https://bsky.app/intent/compose?text=timestamp-flex%3A%20Hash%20a%20text%20claim%20with%20a%20local%20timestamp%20and%20a%20Solana%20v1%20byte%20meter%20https%3A%2F%2Fgithub.com%2Fnirholas%2Ftimestamp-flex) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Ftimestamp-flex) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Ftimestamp-flex&t=timestamp-flex%3A%20Hash%20a%20text%20claim%20with%20a%20local%20timestamp%20and%20a%20Solana%20v1%20byte%20meter) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Ftimestamp-flex&title=timestamp-flex%3A%20Hash%20a%20text%20claim%20with%20a%20local%20timestamp%20and%20a%20Solana%20v1%20byte%20meter)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/timestamp-flex` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/timestamp-flex/issues) or [start a discussion](https://github.com/nirholas/timestamp-flex/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/timestamp-flex)](https://github.com/nirholas/timestamp-flex/graphs/contributors)

<!-- /three.ws:growth -->
