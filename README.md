<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/images/seal-payment-reference-dark.png">
  <img src="./docs/images/seal-payment-reference-light.png" width="100%" alt="Seal payment reference. A changed account is refused until it is reviewed. All payments are simulated. Two account numbers: the approved one has a tick, the changed one has a cross.">
</picture>

# Seal payment reference

<img src="./ron/ron-stop.png" align="right" width="150" alt="Rón, the Seal mascot, holding up a flipper to say stop">

An email says your supplier has a new bank account. Your AI agent believes it and asks to pay.

This small example shows how to refuse that payment. A person approves one exact payment. The agent asks. If the supplier, account, amount or currency is different, the payment is refused. An approval works once.

It runs on your computer with test data. No packages to install and no AI key needed.

## Try it

You need Node.js 24 or later.

```sh
git clone https://github.com/Aqta-ai/seal-payment-reference.git
cd seal-payment-reference
node examples/approved-payment.mjs .data/example
```

The example asks to pay a changed account and is refused. A scripted review stands in for the person and approves the new details, the payment goes through once, and a second try is refused. Then it saves a signed record.

Check the record:

```sh
node scripts/verify-reference.mjs --key .data/example/pinned-key.json --record .data/example/record.json
```

Now check a copy where the amount was changed by one cent:

```sh
node scripts/verify-reference.mjs --key .data/example/pinned-key.json --record .data/example/edited-record.json
```

The first prints `"valid":true`. The second prints `"valid":false`.

## See it in a browser

```sh
PREVIEW_MODE=refuse node scripts/preview-scripted.mjs
```

Open http://localhost:4182. A script plays the AI agent here, and the screen says so. To use a real model with your own key, see [the details](docs/DETAILS.md#run-with-your-own-model-key).

## Where the check happens

| Step | File |
|---|---|
| The agent reads the documents and proposes a payment | `src/document-agent.mjs` |
| The proposal is compared with what a person approved | `src/workflow.mjs` |
| The approval is used up and the payment is written, together | `src/workflow.mjs` |
| Each step is signed | `src/reference-journal.mjs` |

The agent has no tool that can approve a payment. Comparing exact values is what refuses the wrong one. The signature lets somebody else check the record later.

Run the tests with `npm test`.

## Use Seal itself

This repository is a teaching example with its own record format. It does not call the hosted service. Seal itself is a separate hosted service and is not open source. To put the check in front of your own agent:

- [Quick start](https://app.aqta.ai/docs/quick-start): get a signed demo refusal without a key
- [`aqta-seal`](https://www.npmjs.com/package/aqta-seal): wrap an agent's payment tool in Node.js
- [`aqta-verify-receipt`](https://www.npmjs.com/package/aqta-verify-receipt): check Seal's signed records offline
- [What Seal does](https://aqta.ai/seal)

## What this example leaves out

- It connects to no bank and moves no money.
- The signing key is made on your computer, so a valid record shows it wasn't changed after signing, not who approved it.
- It keeps approvals and a simulated ledger in one local database. A real payment system also needs sign-in, key storage and bank results.

[More about how it works](docs/DETAILS.md)

## Licence

The reference source code and documentation use the [Apache License 2.0](LICENSE). See [NOTICE](NOTICE) for attribution. The unmodified Seal mascot has separate [artwork terms](ASSETS.md); names and marks do not transfer with the code licence. Private Seal fonts, logos, doodles, theme and presentation files are excluded.
