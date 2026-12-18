# Age verification approaches

## What is age verification?
Age verification confirms that a person meets a minimum age (for example 18 or 21) before accessing a product or service. It is different from full identity verification: sometimes you need only "over 18", not a name.

## What are the main approaches?
| Approach | How it works | Notes |
|---|---|---|
| Document-based | Read the date of birth from an ID document (OCR, MRZ or barcode) and compute age | Most precise; collects more personal data; needs document checks |
| Facial age estimation | A model estimates age from a face image | No document needed; has an error margin, so a buffer is used |
| Database or credential checks | Query a trusted source, or accept a verifiable credential | Depends on local availability |
| Self-declaration | User states a birth date | Weak; usually combined with other controls |

## How does facial age estimation work?
A model predicts age from a face. Because estimates have error, services commonly set a "challenge age" above the legal minimum: someone who looks younger than the buffer is asked for a document. NIST publishes independent results on [age estimation and verification](https://www.nist.gov/publications/face-analysis-technology-evaluation-age-estimation-and-verification) and an [evaluation page](https://pages.nist.gov/frvt/html/frvt_age_estimation.html).

## How accurate is facial age estimation?
Accuracy varies by model, image quality, age range and population. Estimates are least reliable close to the threshold age, which is exactly where services need them. Evaluate on your own users and use a buffer and a fallback.

## What is a sensible design?
1. Start with the least intrusive method that meets your risk level (for example age estimation with a buffer).
2. Add liveness so the estimate is of a real, present person. See [Face liveness and PAD](02-face-liveness-pad.md).
3. Fall back to document-based verification for borderline cases. See [ID document verification](03-id-document-verification.md).
4. Keep only the result ("over 18: yes") where the law and your purpose allow it, not the image.

## How do I try it?
The hub exposes `POST /face/age`, taking an `image` and an optional `minimum_age`. Engines can time out under load, so handle `engine_unavailable` errors. See the [documentation](https://solutions.faceonlive.si/docs?utm_source=github&utm_medium=readme&utm_campaign=kyc-guides#clients).

> Not legal advice. Regulations differ by country and change over time. Check primary sources and ask a qualified professional about your obligations.
