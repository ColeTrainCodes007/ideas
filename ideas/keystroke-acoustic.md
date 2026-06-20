# Keystroke Acoustic Reconstruction

> Reconstructing what you typed from the sound of your keyboard — including through Zoom calls.

---

Every key on a keyboard produces a slightly different sound. The difference comes from the key mechanism itself — the spring, key travel, and bottom-out — not the finger, which means the signature is consistent enough to classify.

Convert a short audio clip of a keystroke to a mel-spectrogram (a 20–50ms window around the impact), train a CNN on those spectrograms, and you get a per-key classifier. A 2023 paper out of the UK did this on a MacBook Pro and hit 93% accuracy using a phone mic placed nearby — and 91.7% accuracy using audio captured through a Zoom call.

Layer a language model on top of the per-key predictions and accuracy climbs further. Even an 85% per-key model becomes highly accurate when "thr" gets corrected to "the" by context.

**Why the Zoom angle matters:**

You don't need physical access to someone's room. You just need to be on a call with them while they type. The ambient keystroke sounds bleeding into their mic are enough. This applies to any VoIP — Zoom, Meet, Teams, Discord.

**The more interesting build:**

Rather than recreating the attack (papers already exist), build the countermeasure: a macOS menubar tool that detects when a call is active and injects low-level keystroke-masking noise into the mic stream. Attack + defense in one project.

**Status:** Attack is proven in research. Countermeasure tool doesn't exist as a clean open-source project yet.
