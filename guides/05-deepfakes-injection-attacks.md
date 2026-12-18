# Deepfakes, injection attacks and layered defenses

## What is a deepfake?
A deepfake is synthetic or manipulated media, usually produced with machine learning, that shows a person doing or saying something they did not. For identity verification the concern is a fabricated face image or video submitted as a selfie or liveness capture. Overview: [Deepfake on Wikipedia](https://en.wikipedia.org/wiki/Deepfake).

## What is the difference between a presentation attack and an injection attack?
- A **presentation attack** presents something to the camera: a print, a screen, a mask. PAD is designed for this. See [Face liveness and PAD](02-face-liveness-pad.md).
- An **injection attack** bypasses the camera and feeds fabricated data into the capture pipeline: a virtual camera, an emulator, a hooked app, or a modified API request. A deepfake injected this way never passes in front of a real lens, so camera-based PAD may not see it.

Deepfakes can be used in both: shown on a screen (presentation) or injected as a video stream (injection).

## How are deepfakes detected?
Detectors look for traces that generation methods leave: blending boundaries, inconsistent lighting or reflections, unnatural eye or teeth detail, frequency-domain artifacts and temporal inconsistency across frames. Research benchmarks include the [Deepfake Detection Challenge dataset](https://arxiv.org/abs/2006.07397), [FaceForensics++](https://github.com/ondyari/FaceForensics) and [DeepfakeBench](https://github.com/SCLBD/DeepfakeBench).

Detectors face a known generalization problem: a model trained on yesterday's generators can miss new ones. Treat any detector as one signal with measured error rates, not as proof.

## What does a layered defense look like?
No single control stops everything. Combine controls so that an attacker must beat several at once:
1. **Capture integrity.** Use your own SDK or a trusted capture component. Detect virtual cameras, emulators, rooted devices and tampered apps where the platform allows. Sign or authenticate the capture session on the server.
2. **Presentation attack detection** on the face and on the document.
3. **Deepfake and synthetic-image detection** on selfies and on document portraits.
4. **Document checks:** MRZ consistency, field cross-checks, document liveness/forensics.
5. **Face match** between selfie and document portrait.
6. **Risk signals:** device, network and behavior; velocity checks (many attempts from one device or one face); duplicate-face search across your user base with 1:N.
7. **Step-up and review.** Escalate gray-zone cases to manual review or stronger verification.

## What are practical tips?
- Log which check produced which signal so you can investigate fraud rings later.
- Rate-limit attempts and watch for repeated near-identical submissions.
- Re-test regularly. Attack tooling changes quickly, so a static defense ages.
- Keep human review for high-value outcomes.

## What can detection not guarantee?
Detection reduces risk; it does not eliminate it. Error rates differ by generator, compression and device. Publish and track your own measured numbers rather than relying on a vendor's headline claim.

## How do I try it?
See the [DeepFake-Detection-SDK-Linux](https://github.com/FaceOnLive/DeepFake-Detection-SDK-Linux) repository and the [documentation](https://solutions.faceonlive.si/docs?utm_source=github&utm_medium=readme&utm_campaign=kyc-guides). Related: [Face-Liveness-Detection-SDK-Linux](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Linux) for presentation attacks.
