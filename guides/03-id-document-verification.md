# ID document verification: what is checked and what is not

## What is on an identity document?
Most government identity documents combine several data carriers:
- **Visual inspection zone (VIZ):** printed text, portrait, signature, security printing, holograms or other optically variable features.
- **Machine readable zone (MRZ):** standardized lines of text at the bottom of passports and many ID cards, designed for OCR.
- **Barcode:** many driver licenses carry a 2D barcode with the same fields.
- **Chip:** electronic passports and some ID cards contain a contactless chip read over NFC. Reading and cryptographically verifying a chip is a separate technique from image-based checks and is not covered here.

## What are the MRZ and ICAO Doc 9303?
[ICAO Doc 9303](https://www.icao.int/publications/doc-series/doc-9303) defines Machine Readable Travel Documents. The MRZ formats are:
| Format | Typical use | Layout |
|---|---|---|
| TD1 | ID cards | 3 lines of 30 characters |
| TD2 | Some ID cards | 2 lines of 36 characters |
| TD3 | Passports | 2 lines of 44 characters |

(Visas use their own formats, MRV-A and MRV-B.) Fields include document type, issuing state, name, document number, nationality, date of birth, sex and expiry date. The filler character `<` pads unused positions and separates name parts.

## How does the MRZ check digit work?
Several fields are followed by a check digit so that an OCR misread is likely to be detected. The method is the same for every field:
1. Convert each character to a value: digits keep their value, letters A to Z become 10 to 35, and `<` is 0.
2. Multiply by repeating weights 7, 3, 1 (first character by 7, second by 3, third by 1, then repeat).
3. Add the products and take the remainder after dividing by 10. That is the check digit.

Worked example using the date of birth 740812 from the fictional specimen shown in ICAO Doc 9303:
`7*7 + 4*3 + 0*1 + 8*7 + 1*3 + 2*1 = 49 + 12 + 0 + 56 + 3 + 2 = 122`, and 122 mod 10 = **2**. The specimen MRZ shows 2 after the birth date. The same method gives 9 for the expiry date 120415 and 6 for the document number `L898902C3`.

A valid check digit does not prove the document is genuine; it only shows the characters are consistent. A forger can compute check digits too. Passports also have a composite check digit over several fields.

## OCR vs MRZ vs barcode: which should I read?
| Source | Strength | Weakness |
|---|---|---|
| OCR of the VIZ | Works on any document with text; needed for names in local scripts | Sensitive to glare, blur and fonts; many templates |
| MRZ | Standardized, check digits, language-neutral | Only on documents that have it; Latin transliteration |
| Barcode | Structured and precise | Format varies by issuer; can be copied |

Good systems read more than one source and compare. A mismatch between the printed name and the MRZ name is a useful signal.

## What are document liveness and forensics checks?
Document liveness asks whether the submitted image shows a genuine physical document captured live, rather than a copy. Typical document attack types:
- **Screen replay:** photographing a document displayed on a screen.
- **Printed copy:** photographing a photocopy or print.
- **Portrait replacement:** a genuine template with the photo swapped.
- **Digital tampering:** edited text or images.

Cues include moire, reflections, missing optically variable features, edge and font inconsistencies and image-level traces of editing. The FaceOnLive Identity Hub `POST /documents/liveness` returns scores for portrait replacement, printed copy and screen replay with an overall `genuine` or `suspected_attack` decision.

## How do automated checks handle expiry and specimen documents?
Compare the expiry date with today's date and flag specimens or sample documents, which are meant for illustration. The hub's document read result includes `is_expired` and `is_specimen` fields.

## What can automated document checks not do?
- They cannot confirm that the issuing authority actually issued the document unless you check against an authoritative source (for example a chip, a registry or the issuer).
- They cannot catch every high-quality forgery, especially against document types the system has few examples of.
- They cannot judge whether the person presenting a genuine document is its rightful owner. That needs face matching and liveness.
- Coverage varies by country and document version; keep a manual review path.

## What datasets exist for document analysis research?
The MIDV papers describe datasets of mock identity documents: [MIDV-500](https://arxiv.org/abs/1807.05786), [MIDV-2019](https://arxiv.org/abs/1910.04009) and [MIDV-2020](https://arxiv.org/abs/2107.00396). Real identity documents are personal data, so public datasets use mock or specimen documents.

## How do I try it?
`POST /documents/read` takes `front` (and optional `back`) and returns the fields, with values masked unless the API key permits PII and `reveal_pii=true` is sent. See the [documentation](https://solutions.faceonlive.si/docs?utm_source=github&utm_medium=readme&utm_campaign=kyc-guides#doc-linux) and the repositories [ID-Card-Passport-Recognition-SDK-Linux](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Linux) and [ID-Document-Liveness-Detection-SDK-Linux](https://github.com/FaceOnLive/ID-Document-Liveness-Detection-SDK-Linux). For a parser of MRZ lines, see [mrz-parser](https://github.com/FaceOnLive/mrz-parser).
