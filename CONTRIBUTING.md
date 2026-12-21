# Contributing

This repository contains a small n8n Code-node sample for matching inbound Gmail replies to the correct prospect record. The full private outbound workflow is not included.

## Local development

Install Node.js 22 or a compatible maintained Node.js version, then run from the repository root:

```sh
node tests/wf02-replies.test.js
```

The harness uses mocked n8n inputs and the Node.js standard library; no Gmail account, real prospect data, or network access is required. Do not run live email sends to reproduce a bug.

## Issues and pull requests

Include the observed behavior, expected behavior, a minimal synthetic example and the Node.js version. For fixes, add a regression test that reproduces the failure. Keep the thread identifier, opt-out behavior and test-mode recipient restrictions intact. Never include credentials, real email addresses, customer records, private messages, or production configuration in an issue or pull request. Use synthetic fixtures instead.

Report suspected security problems privately through the maintainer's GitHub profile rather than posting exploit details or credentials in a public issue. Do not assume a production support SLA.
