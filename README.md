# Stop Certifying AI

By Nicholas Templeman, CSOAI Ltd (UK Companies House 16939677)

URL: https://councilof.ai

# Stop "Certifying" AI. Start Receiving It.

Every AI governance framework in 2026 still ends with the same ritual: an auditor writes a PDF, the vendor displays a badge, and the seal expires 12 months later. By month 13, the model has been retrained three times. The badge says nothing about today's behavior.

CSOAI's GSPC (Governance Signed Public Card) replaces the badge with a receipt:

1. **Measure** the AI on a public axis (transparency, safety, fairness, etc.)
2. **Sign** the measurement with Ed25519 — a one-way cryptographic signature
3. **Anchor** the signature to Bitcoin so nobody can rewrite history
4. **Publish** the card at `councilof.ai/api/gspc/{sha256}`
5. **Verify** anywhere — offline, no account needed

The card doesn't say "this AI is safe forever." It says "this AI was measured on this date, on this axis, by this method, and here's the cryptographic proof."

If the AI changes tomorrow, the old card stays valid. If someone tampers with the card, the signature breaks. If you want to know what changed, you measure it again and issue a new card.

That's it. That's the whole system.

The board at [councilof.ai/board](https://councilof.ai/board) shows 22 axes, hundreds of measurements, and a public-root Merkle tree you can verify yourself.

---

**Nicholas Templeman**, founder, CSOAI Ltd (UK 16939677).

---

## About CSOAI

CSOAI (Council of AI) is the UK's sovereign AI governance measurement body.
Live board: https://councilof.ai/board — 22 axes measured, signed, verifiable.

---

## See also

- [awesome-csoai-repos](https://github.com/CSOAI-ORG/awesome-csoai-repos) — index of all 41+ CSOAI repos
- [councilof-ai](https://github.com/CSOAI-ORG/councilof-ai) — main CSOAI repo
- [councilof.ai](https://councilof.ai) — live measurement board
