# eKYC: overview and typical flow

## What is eKYC?
eKYC (electronic know-your-customer) is the remote version of customer identity checks that regulated businesses perform when they onboard a customer. Instead of showing a document in a branch, the customer uses a phone or browser: they photograph an identity document, take a selfie, and the service decides whether the person is who they claim to be. Background on KYC as a practice is on [Wikipedia](https://en.wikipedia.org/wiki/Know_your_customer).

## What is the difference between KYC, eKYC and IDV?
- **KYC** is the obligation and process of knowing your customer, including risk assessment and ongoing monitoring.
- **eKYC** is KYC performed digitally and remotely.
- **Identity verification (IDV)** is the identity-proofing step inside KYC: establishing that the person is real, is who they claim, and is present.
- **AML screening** (sanctions, politically exposed persons, adverse media) is a separate step usually run after identity is established.

## What does a typical eKYC flow look like?
1. **Capture the document.** The user photographs the front (and back) of an ID card, passport or driver license. Good capture guidance (glare, edges, focus) matters more than most teams expect.
2. **Read the document.** The system extracts the printed fields with OCR, reads the machine readable zone (MRZ) where present, and may read a barcode. See [ID document verification](03-id-document-verification.md).
3. **Check the document.** Format checks, MRZ check digits, expiry date, consistency between fields, and document liveness/forensics checks (is this a live document or a photo of a screen or a printout?).
4. **Capture a selfie with liveness.** The system checks that a real person is present, not a photo, screen or mask. See [Face liveness and PAD](02-face-liveness-pad.md).
5. **Match the face.** The selfie is compared 1:1 with the portrait on the document. See [Face matching](04-face-matching.md).
6. **Decide.** Combine the signals into pass, fail or manual review. Record the reasons.
7. **Screen and store.** Run sanctions/PEP checks if required, store only what you need, and apply your retention policy. See [Data protection](07-data-protection-biometrics.md).

## Why do some verifications go to manual review?
A pass/fail threshold on each check creates a gray zone. A common design is three outcomes: pass, fail and review. Scores close to the threshold, a blurry portrait, a worn document, or an unusual document type send the case to a human. Reviewers need the images, the check results and the reason code, not just a score.

## What can go wrong?
- Poor capture conditions (low light, glare, motion blur) cause false rejections. Fix them in the capture UI first.
- Thresholds copied from a demo rarely suit your population and risk. Tune them on your own data. See [Face matching](04-face-matching.md).
- Attackers target the weakest link: documents, selfies, or the camera pipeline. See [Deepfakes and injection attacks](05-deepfakes-injection-attacks.md).

## Which standards and guidance are relevant?
- NIST [SP 800-63 Digital Identity Guidelines](https://pages.nist.gov/800-63-4/), including [SP 800-63A on enrollment and identity proofing](https://pages.nist.gov/800-63-4/sp800-63a.html).
- ETSI [TS 119 461](https://www.etsi.org/deliver/etsi_ts/119400_119499/119461/01.01.01_60/ts_119461v010101p.pdf) on identity proofing for trust service subjects.
- The FATF has published guidance on digital identity for AML/CFT; see fatf-gafi.org.
- The EU [eIDAS](https://en.wikipedia.org/wiki/EIDAS) framework and the [EU Digital Identity Wallet](https://ec.europa.eu/digital-building-blocks/sites/display/EUDIGITALIDENTITYWALLET/EU+Digital+Identity+Wallet+Home) for European context.

> Not legal advice. Regulations differ by country and change over time. Check primary sources and ask a qualified professional about your obligations.

## How does FaceOnLive fit in?
FaceOnLive provides on-premise SDKs for document recognition, face liveness, face recognition and document liveness, exposed through the Identity Hub REST API (`/api/v1`). The hub has a `POST /verify` call that combines document read, document liveness, selfie liveness and face match into one pass/fail/review decision. See the [documentation](https://solutions.faceonlive.si/docs?utm_source=github&utm_medium=readme&utm_campaign=kyc-guides#clients) and the repos [ID-Card-Passport-Recognition-SDK-Linux](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Linux), [Face-Liveness-Detection-SDK-Linux](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Linux), [Face-Recognition-SDK-Linux](https://github.com/FaceOnLive/Face-Recognition-SDK-Linux) and [ID-Document-Liveness-Detection-SDK-Linux](https://github.com/FaceOnLive/ID-Document-Liveness-Detection-SDK-Linux).
