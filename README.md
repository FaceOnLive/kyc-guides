<p align="center">
  <a href="https://faceonlive.com/?utm_source=github&utm_medium=readme&utm_campaign=kyc-guides"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/faceonlive-banner.svg" alt="FaceOnLive" width="288" height="100"></a>
</p>

<p align="center">
  <a href="https://solutions.faceonlive.si/docs?utm_source=github&utm_medium=readme&utm_campaign=kyc-guides#clients"><b>Read the docs</b></a> ·
  <a href="https://huggingface.co/FaceOnLive"><b>Try live demos</b></a> ·
  <a href="https://solutions.faceonlive.si/?utm_source=github&utm_medium=readme&utm_campaign=kyc-guides"><b>Get a trial</b></a> ·
  <a href="https://faceonlive.com/contacts/?utm_source=github&utm_medium=readme&utm_campaign=kyc-guides"><b>Talk to us</b></a>
</p>

# KYC Guides: eKYC, Face Liveness, ID Verification and Face Matching

Practical, vendor-neutral guides to **eKYC**, **face liveness detection**, **ID document verification**, **face matching** and **deepfake defenses**. They explain the concepts, the error metrics (APCER, BPCER, FAR, FRR) and the trade-offs, with pointers to standards and open resources. This is a docs-only repository: there is nothing to install.

## Guides

1. [eKYC overview and typical flow](guides/01-ekyc-overview.md) - What eKYC is and the steps from capture to decision.
2. [Face liveness and PAD](guides/02-face-liveness-pad.md) - Attack types, passive vs active, APCER and BPCER.
3. [ID document verification](guides/03-id-document-verification.md) - Document anatomy, MRZ and ICAO 9303, check digits, document liveness.
4. [Face matching](guides/04-face-matching.md) - 1:1 vs 1:N, similarity scores, thresholds, FAR/FRR.
5. [Deepfakes and injection attacks](guides/05-deepfakes-injection-attacks.md) - Layered defenses against synthetic media and pipeline attacks.
6. [Age verification](guides/06-age-verification.md) - Document-based vs facial age estimation, buffers, fallbacks.
7. [Data protection and biometric data](guides/07-data-protection-biometrics.md) - Consent, retention, GDPR Article 9 basics, deployment options.
8. [Glossary](guides/08-glossary.md) - Definitions of identity verification terms.

For a curated list of open-source tools, standards and datasets, see [awesome-id-verification](https://github.com/FaceOnLive/awesome-id-verification).

## FAQ

### What is eKYC and how does it work?
eKYC is remote customer identity verification: the user captures an ID document and a selfie, the system reads and checks the document, checks liveness, matches the face to the document portrait, and returns pass, fail or review. See [eKYC overview](guides/01-ekyc-overview.md).

### What is the difference between liveness detection and face matching?
Liveness checks that a live person is present. Face matching checks that two images show the same person. eKYC needs both. See [Face liveness and PAD](guides/02-face-liveness-pad.md) and [Face matching](guides/04-face-matching.md).

### What do APCER and BPCER mean?
APCER is the share of attacks wrongly accepted as genuine; BPCER is the share of genuine users wrongly rejected as attacks. Both are defined in ISO/IEC 30107-3. See the [liveness guide](guides/02-face-liveness-pad.md#how-is-pad-performance-measured-apcer-and-bpcer).

### How does an MRZ check digit work?
Characters are converted to values, multiplied by repeating weights 7, 3, 1, summed, and reduced modulo 10. A worked example is in the [document guide](guides/03-id-document-verification.md#how-does-the-mrz-check-digit-work).

### Is this legal advice?
No. These guides are educational. Regulations vary and change, so check primary sources and consult a qualified professional.

## Related repositories

| Repository | What it is |
|---|---|
| [awesome-id-verification](https://github.com/FaceOnLive/awesome-id-verification) | Curated list of open-source tools, standards and datasets |
| [ID-Card-Passport-Recognition-SDK-Linux](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Linux) | ID card and passport recognition SDK |
| [Face-Liveness-Detection-SDK-Linux](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Linux) | Face liveness detection SDK |
| [Face-Recognition-SDK-Linux](https://github.com/FaceOnLive/Face-Recognition-SDK-Linux) | Face recognition SDK |
| [ID-Document-Liveness-Detection-SDK-Linux](https://github.com/FaceOnLive/ID-Document-Liveness-Detection-SDK-Linux) | ID document liveness SDK |
| [DeepFake-Detection-SDK-Linux](https://github.com/FaceOnLive/DeepFake-Detection-SDK-Linux) | Deepfake detection SDK |
| [IDV-Agent](https://github.com/FaceOnLive/IDV-Agent) | Identity verification agent |
| [mrz-parser](https://github.com/FaceOnLive/mrz-parser) | MRZ parser and check-digit validator |
| [liveness-eval-toolkit](https://github.com/FaceOnLive/liveness-eval-toolkit) | Compute APCER and BPCER from your scores |
| [ekyc-reference-app](https://github.com/FaceOnLive/ekyc-reference-app) | Reference eKYC application |

## Get the FaceOnLive Identity Hub

The FaceOnLive SDKs described in these guides are exposed through the FaceOnLive Identity Hub REST API (`/api/v1`), which ships with every solution. [Request a trial](https://solutions.faceonlive.si/?utm_source=github&utm_medium=readme&utm_campaign=kyc-guides). Hosted alternative: [hosted API](https://solutions.faceonlive.si/hosted-api?utm_source=github&utm_medium=readme&utm_campaign=kyc-guides).

## License

[MIT](LICENSE)
