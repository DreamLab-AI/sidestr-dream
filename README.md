# sidestr:dream: mirror

The DreamLab DREAM sidechain beside Bitcoin testnet5 (`parent: tbtc5`, BIP95), a [sidestr](https://github.com/sidestr/spec) chain with one signer. It replaces `sidestr:dreamlab`, which sat beside testnet4. Its coins are test coins with no value, and DREAM is an unbacked play token.

This repository is a **mirror** in the sense of SPEC section 11:

- `chain.json`: the sealed chain document. Its `signer` announces the tip on Nostr as kind 33333.
- `chain-event.json`: the same document as a signed kind 3500 event. Its id is the chain's hash, `e02601253f422fa113d7abc8d260b7e1de8513567733ceb2888caca3eeb70f11`.
- `blocks.dat` and `blocks.json`: the blocks (`[u32 height][u32 size][block]`) and their index.

Read it from `https://raw.githubusercontent.com/DreamLab-AI/sidestr-dream/main`.

Peg-outs are recorded on the chain but not paid automatically.
