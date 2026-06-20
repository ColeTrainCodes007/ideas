# Thermal-Gated NAND PUF

> Temperature as a decryption key, bound to a specific physical chip.

---

NAND flash stores data as trapped electron charge. That charge leaks over time, and the rate of leakage is directly controlled by temperature. A cell that has degraded enough will sit right at the threshold between states — cool it a few degrees and it reads as 1, warm it and it reads as 0.

No two NAND dies degrade identically. The pattern of which cells are marginal, and at what temperature they tip, is unique to each physical chip. It cannot be transferred to another chip.

The idea: use that pattern as a hardware key. Data written to cells engineered to be marginal is only coherent at a specific temperature window. Outside that window, those cells read as noise. Destroy the chip and the key is gone. Clone the chip and the marginal cell pattern doesn't transfer.

This extends the existing concept of a Physical Unclonable Function (PUF) with a second axis — temperature — that existing PUF schemes don't exploit.

**The hard parts:**

Consumer SSD controllers run wear leveling and ECC that actively correct the marginal cell behavior this depends on. Implementation requires direct die access, bypassing the controller entirely. Temperature precision matters — threshold windows may be as narrow as 2–5°C. And marginal cells drift further over time, so a fuzzy extractor with error-correcting codes is needed to stabilize the derived key.

**Why it's interesting:**

A stolen chip is not enough. The attacker also needs the correct temperature, which isn't stored anywhere. The key is physically locked to both the hardware and a thermal condition simultaneously.

Full concept with architecture diagram and prior art: [thermal-puf repo](https://github.com/spencercshoaf/thermal-puf)

**Status:** Concept only. The physics is established. The engineering is the open problem.
