# Ultrasonic Beacon Detection

> The inaudible tones apps use to track you across devices — and how to catch them.

---

Advertisers and analytics companies play tones in the 18–22kHz range through device speakers. Human hearing tops out around 20kHz, so these are effectively silent. But phone microphones pick them up just fine.

When your phone hears one of these tones, it can link your phone to whatever device played it — your TV, your laptop, a speaker in a store — without cookies, without an account, without you doing anything. This is called cross-device tracking via ultrasonic beacons, and it's been deployed in real apps.

The standard SDKs for this (SilverPush, Shopkick, others) are embedded in ordinary apps. The user has no idea their microphone is listening for inaudible signals from other devices in the room.

**What a detection tool would do:**

Monitor the mic for energy in the 18–22kHz band continuously. Log when a beacon is detected, what frequency, what device was likely the source (based on which other devices were active). Alert in real time. Build a timeline of when you were targeted.

On a Mac this is straightforward with `sounddevice` or `pyaudio` — the built-in mic captures up to 22kHz and a bandpass filter isolates the relevant range.

**Why almost nobody knows about this:**

It got a brief press cycle around 2015–2016 when researchers first documented it. Google quietly restricted microphone access for apps using the SDK. But the technique still works anywhere a sufficiently permissioned app can access a microphone.

**Status:** Buildable now on Mac with no special hardware. No clean open-source detection tool exists.
