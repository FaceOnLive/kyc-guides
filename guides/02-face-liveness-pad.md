# Face liveness detection and presentation attack detection (PAD)

## What is face liveness detection?
Face liveness detection decides whether the face in front of a camera belongs to a live person present at capture time, rather than a photo, a replayed video, a mask or another artifact. In the ISO/IEC 30107 standards the formal term is **presentation attack detection (PAD)**. The term "liveness" is common in the industry and mostly means PAD for faces.

## What is a presentation attack?
ISO/IEC 30107-1 defines a presentation attack as a presentation to the biometric capture subsystem with the goal of interfering with the operation of the system. The object used is a **presentation attack instrument (PAI)**. Everything in this guide about PAD concerns attacks on the sensor in front of the user. Attacks that bypass the camera are covered separately in [Deepfakes and injection attacks](05-deepfakes-injection-attacks.md).

## What kinds of presentation attacks are there?
| Attack | Example PAI | Typical visual cues |
|---|---|---|
| Print | Photograph on paper, cut-out mask | Paper texture, flat depth, missing micro-motion |
| Screen replay | Photo or video on a phone, tablet or monitor | Moire patterns, screen glare, bezel, color gamut shift |
| 3D mask | Silicone, resin or paper-craft mask | Skin texture, eye regions, edge artifacts |
| Partial attack | Cut-out eyes, glasses, partial masks | Inconsistencies around the eyes or mouth |
| Makeup or prosthetics | Heavy cosmetics, appearance alteration | Hard to separate from legitimate variation |

The list is illustrative, not exhaustive; attackers adapt.

## What is the difference between passive and active liveness?
- **Active liveness** asks the user to do something: blink, turn the head, say digits, follow a moving dot. It adds friction and can be recorded and replayed, but it defends against simple photos.
- **Passive liveness** analyzes a single image or short capture without asking anything. It is easier for users. Its strength depends on the model and on the quality of the capture.
- **Challenge-response with light** (flashing colors and checking the reflection) sits between the two.

Neither is automatically better. Test the combination you deploy against the attacks you expect. For research background, see the survey [Deep Learning for Face Anti-Spoofing](https://arxiv.org/abs/2106.14948).

## How is PAD performance measured (APCER and BPCER)?
ISO/IEC 30107-3 defines the testing and reporting methodology. Two error rates are central:
- **APCER (attack presentation classification error rate):** the proportion of attack presentations, for a given PAI species, that are incorrectly classified as bona fide (genuine). Lower is better for security.
- **BPCER (bona fide presentation classification error rate):** the proportion of genuine presentations incorrectly classified as attacks. Lower is better for usability.

Like FAR and FRR in matching, they trade off: raising the PAD threshold lowers APCER and raises BPCER. Reports normally give APCER per attack type (the worst-case species matters most) at a stated BPCER. A single "accuracy" figure hides this.

## How do I evaluate a liveness system?
1. Collect bona fide samples from your real user population and device mix.
2. Collect attack samples for each PAI species you care about, using documented procedures.
3. Compute APCER per species and BPCER from your scores at one or several thresholds.
4. Report the threshold, the sample counts and confidence intervals, not only a headline number.
5. Re-test after model, camera or capture-flow changes.

Independent laboratories test against ISO/IEC 30107-3; for example [iBeta](https://www.ibeta.com/biometric-testing/) describes PAD testing at defined levels on its site. NIST also runs a [PAD evaluation](https://pages.nist.gov/frvt/html/frvt_pad.html). Open datasets for research include [CelebA-Spoof](https://github.com/ZhangYuanhan-AI/CelebA-Spoof), [OULU-NPU](https://sites.google.com/site/oulunpudatabase/) and the Idiap [Replay-Attack](https://www.idiap.ch/en/scientific-research/data/replayattack) database. More in [awesome-id-verification](https://github.com/FaceOnLive/awesome-id-verification).

## What can liveness detection not do?
- It does not prove identity. Liveness says "a live person is here"; face matching and document checks say who.
- It does not stop injection attacks by itself.
- Its error rates depend on the capture. A model tested on one camera type may behave differently on another.
- It cannot rule out a coerced or colluding live person.

## How do I try it?
The Identity Hub exposes `POST /face/liveness`, which takes an `image` and an optional `threshold` and returns a `live` or `spoof` decision with a score. See the [documentation](https://solutions.faceonlive.si/docs?utm_source=github&utm_medium=readme&utm_campaign=kyc-guides#fl-linux) and the [Face-Liveness-Detection-SDK-Linux](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Linux) repository.
