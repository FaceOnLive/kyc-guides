# Face matching: 1:1 vs 1:N, similarity scores and thresholds

## What is face matching?
Face matching compares two face images and produces a similarity score. A model converts each face into a numeric vector (an embedding) and the score reflects how close two vectors are. The decision is made by comparing the score to a threshold.

## What is the difference between 1:1 and 1:N?
- **1:1 verification** answers "is this person who they claim to be?" It compares one probe (for example a selfie) against one reference (for example the document portrait). eKYC uses this.
- **1:N identification** (face search) answers "who in this collection is this?" It compares a probe against many enrolled faces and returns ranked candidates. Watchlists, duplicate-account detection and access control use this.

1:N is harder than 1:1: with a larger gallery, the chance of a false hit rises. Thresholds that are fine for 1:1 may be far too loose for 1:N.

## What do FAR, FRR, FMR and FNMR mean?
- **False match rate (FMR) / false acceptance rate (FAR):** the proportion of comparisons between *different* people that are wrongly accepted.
- **False non-match rate (FNMR) / false rejection rate (FRR):** the proportion of comparisons between the *same* person that are wrongly rejected.

Standards-based biometric testing prefers FMR and FNMR for comparison-level errors. FAR and FRR are widely used in practice for the decision-level rates.

## How does the threshold trade off errors?
Raise the threshold and fewer impostors pass (lower FMR), but more genuine users are rejected (higher FNMR). Lower it and the reverse happens. There is no universal best value: choose it from your risk appetite and cost of each error. A bank onboarding high-value accounts may accept more manual review than a low-risk community app.

A **DET curve** plots the two error rates against each other across thresholds and is the standard way to compare systems or operating points; scikit-learn documents the [DET curve](https://scikit-learn.org/stable/modules/model_evaluation.html#det-curve).

## What similarity score is "good enough"?
It depends on the model, the score scale and the population. A similarity of 0.7 means different things in different systems. Do not copy a number from another product's documentation. Instead:
1. Gather matched pairs (same person) and unmatched pairs (different people) from your real capture conditions.
2. Compute FMR and FNMR across thresholds.
3. Pick the operating point that meets your FMR target, then check that FNMR is acceptable.
4. Review gray-zone scores manually rather than forcing pass or fail.

The FaceOnLive hub returns a `similarity` and a `policy` object that states the threshold used and its source, so a decision can be explained later.

## Which factors reduce accuracy?
Image quality (blur, low light, compression), pose and occlusion (masks, glasses, hair), age gap between the document portrait and today, and demographic performance differences across models. Independent results are published by NIST in its [Face Recognition Technology Evaluation (FRTE)](https://www.nist.gov/programs-projects/face-recognition-vendor-test-frvt), including the [1:1 verification report page](https://pages.nist.gov/frvt/html/frvt11.html). Standards on face image quality and format include ISO/IEC 19794-5 and ISO/IEC 29794-5; they are sold by ISO, so they are not linked here.

## Is a face match proof of identity?
No. A high score says two images probably show the same person. It says nothing about whether the document is genuine, whether the selfie is a live capture, or whether the document belongs to that person's claimed identity. Combine matching with [liveness](02-face-liveness-pad.md) and [document checks](03-id-document-verification.md).

## How do I try it?
The hub's `POST /face/compare` takes `image1` and `image2`, returning `match` or `no_match`, the similarity and per-face information. Face search uses collections: enroll subjects, then `POST /collections/{name}/search`. See the [documentation](https://solutions.faceonlive.si/docs?utm_source=github&utm_medium=readme&utm_campaign=kyc-guides#fr-linux) and the [Face-Recognition-SDK-Linux](https://github.com/FaceOnLive/Face-Recognition-SDK-Linux) repository.
