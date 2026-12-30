# Trinsic Legal Documents

This repository contains the legal documents that Trinsic publishes on its website. These are the governing terms and policies referenced at [trinsic.id/legal-center](https://trinsic.id/legal-center).

The Markdown files in this repository are the **source of truth** for these documents. The web pages, PDFs, and any other formats are derived from them, and the git history serves as the authoritative record of every revision.

## Documents

| Document                                                     | Slug | Description                                                  |
| ------------------------------------------------------------ | ---- | ------------------------------------------------------------ |
| [Terms of Service](docs/Terms%20of%20Service.md)             | [`/legal/terms-of-service`](https://trinsic.id/legal/terms-of-service) | Governs use of Trinsic's website, platform, and APIs         |
| [Acceptance Tester Terms](docs/Acceptance%20Tester%20Terms.md) | [`/legal/acceptance-tester-terms`](https://trinsic.id/legal/acceptance-tester-terms) | Governs participation in Trinsic's acceptance testing program |
| [Privacy Policy](docs/Privacy%20Policy.md)                   | [`/legal/privacy-policy`](https://trinsic.id/legal/privacy-policy) | How Trinsic collects, uses, and protects personal data       |
| [Cookie Policy](docs/Cookie%20Policy.md)                     | [`/legal/cookie-policy`](https://trinsic.id/legal/cookie-policy) | Use of cookies and similar technologies on Trinsic's website and platform |
| [Online Data Processing Agreement](docs/online-dpa.md)     | [`/legal/online-dpa`](https://trinsic.id/legal/online-dpa) | Data Processing Agreement for customers using Trinsic's services |
| [Technical and Organizational Measures](docs/Online%20TOMs.md) | [`/legal/online-toms`](https://trinsic.id/legal/online-toms) | Technical and Organizational Measures for data protection    |
| [List of Sub-Processors](docs/Online%20Subprocessor%20Disclosure.md) | [`/legal/online-subprocessor-disclosure`](https://trinsic.id/legal/online-subprocessor-disclosure) | Current list of sub-processors engaged by Trinsic            |
| [Google Wallet Relying Party Terms](docs/Online%20Google%20Wallet%20RP%20Terms.md) | [`/legal/online-google-wallet-rp-terms`](https://trinsic.id/legal/online-google-wallet-rp-terms) | Terms for relying parties using Verify with Google Wallet through Trinsic |
| [ConnectID Beneficiary Terms of Service](docs/Online%20ConnectID%20Beneficiary%20Terms.md) | [`/legal/online-connectid-beneficiary-terms`](https://trinsic.id/legal/online-connectid-beneficiary-terms) | Terms for businesses using ConnectID through their Representative |
| [ConnectID End-User Terms of Service](docs/ConnectID%20End-User%20Terms.md) | [`/legal/connectid-end-user-terms`](https://trinsic.id/legal/connectid-end-user-terms) | Terms for individuals using the ConnectID identity service |
| [SPID Service Provider Agreement](docs/SPID%20Service%20Provider%20Agreement.md) | [`/legal/spid-service-provider-agreement`](https://trinsic.id/legal/spid-service-provider-agreement) | Terms for service providers using SPID through Trinsic |
| [Online Dukcapil Match Terms](docs/Indonesia%20Biometric%20Match.md) | [`/legal/indonesia-biometric-match`](https://trinsic.id/legal/indonesia-biometric-match) | Terms for identity verification via Indonesia's Dukcapil system (via VIDA) |
| [Modern Slavery Statement](docs/Modern%20Slavery%20Statement.md) | [`/legal/modern-slavery-statement`](https://trinsic.id/legal/modern-slavery-statement) | Trinsic's transparency statement on modern slavery prevention |
| [Simple ID Terms of Service](docs/Simple%20ID%20Terms%20of%20Service.md) | [`/legal/simple-id-terms-of-service`](https://trinsic.id/legal/simple-id-terms-of-service) | Terms for the Simple ID identity verification service (via RaonSecure) |
| [Simple ID Collection Consent](docs/Simple%20ID%20Collection%20Consent.md) | [`/legal/simple-id-collection-consent`](https://trinsic.id/legal/simple-id-collection-consent) | Consent to collection and use of personal information for Simple ID |
| [Simple ID Disclosure Consent](docs/Simple%20ID%20Disclosure%20Consent.md) | [`/legal/simple-id-disclosure-consent`](https://trinsic.id/legal/simple-id-disclosure-consent) | Consent to disclosure of personal information for Simple ID |

## Contributing

Pull requests are welcome — to fix typos and formatting errors, or to suggest changes to the substance of a document.

Because these are legal documents, **every contribution is reviewed by Trinsic's legal team before it is merged.** A merged change is copied to the website's content system automatically (see [`.github/workflows/sync-to-framer.yml`](.github/workflows/sync-to-framer.yml)) and takes effect once the website is next published. Material changes will be reflected in the document's *Last material update* date.

Every document must start with its title (`# Title`) followed by its `*Last material update: Month D, YYYY*` line; pull requests are checked for this. The file name sets the web address: `Terms of Service.md` is published at `/legal/terms-of-service`, so renaming a file changes its URL.

## Questions

For questions about these documents, contact [legal@trinsic.id](mailto:legal@trinsic.id).
