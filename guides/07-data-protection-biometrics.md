# Data protection and biometric data basics

## Is biometric data personal data?
In most data protection frameworks, yes. Face images and templates used to identify people are personal data and are often treated as sensitive. This guide gives orientation, not legal advice; the rules in your jurisdiction decide.

## What does GDPR Article 9 say about biometric data?
Under the EU General Data Protection Regulation, [Article 9](https://gdpr-info.eu/art-9-gdpr/) deals with special categories of personal data. It includes biometric data processed for the purpose of uniquely identifying a natural person. Processing such data is prohibited by default unless one of the listed conditions applies, such as explicit consent or another condition in Article 9(2). Which condition fits depends on your purpose and on national law, and member states may add rules. The EDPB has published [guidelines on facial recognition technology](https://www.edpb.europa.eu/our-work-tools/our-documents/guidelines/guidelines-052022-use-facial-recognition-technology-area_en) for law enforcement; they are a useful reference for principles such as necessity and proportionality, but they do not directly address commercial eKYC. The official regulation text is on EUR-Lex. Other regions have their own laws; some US states, for example, regulate biometric identifiers. Ask a lawyer about yours.

## What are the basic principles to follow?
- **Purpose limitation and data minimization:** collect only what the verification needs.
- **Consent or another lawful basis,** documented, and a clear notice to the user in plain language.
- **Retention limits:** delete images and templates when the purpose is fulfilled or the retention period ends. Decide this up front.
- **Security:** encrypt in transit and at rest, restrict access, log access.
- **Data protection impact assessment:** in the EU, large-scale processing of special-category data typically calls for one; confirm with your advisor.
- **User rights:** access, deletion and objection processes that actually work.
- **Alternatives:** consider offering a non-biometric path where required or fair.

## What should I store?
Prefer storing the decision, the reason codes and timestamps over raw images or embeddings. If regulation requires evidence retention (AML rules often set a minimum period), store the minimum needed and protect it. Mask personal data in logs. The FaceOnLive hub masks field values by default and reveals them only for keys with PII permission.

## On-device vs on-premise vs cloud: what is the difference?
| Deployment | Where data is processed | Considerations |
|---|---|---|
| On-device | The user's phone | Least data leaves the device; model size and device variety limit options; harder to trust the client |
| On-premise | Your own servers | You control data location and retention; you operate the infrastructure |
| Cloud / hosted | A provider's servers | Fast to start; data goes to a processor; needs a data processing agreement and a data-location review |

No option is automatically compliant. Data residency, processor contracts and the provider's retention behavior matter as much as location.

## How do I try on-premise?
FaceOnLive SDKs run on your own Linux servers behind the Identity Hub REST API, so images do not need to leave your environment. See the [documentation](https://solutions.faceonlive.si/docs?utm_source=github&utm_medium=readme&utm_campaign=kyc-guides#clients) and the [hosted API](https://solutions.faceonlive.si/hosted-api?utm_source=github&utm_medium=readme&utm_campaign=kyc-guides) if you prefer a hosted option.

> Not legal advice. Regulations differ by country and change over time. Check primary sources and ask a qualified professional about your obligations.
