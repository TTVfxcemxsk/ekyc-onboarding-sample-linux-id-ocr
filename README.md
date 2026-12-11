# eKYC Customer Onboarding on Linux Python ID OCR

## Where this fits

Digital onboarding has to prove that the person on camera is the person on the document. The live selfie is the capture and the document photo is the reference, so the match step can be added once your backend is in place.

Verify new customers during digital onboarding by matching a live selfie against the ID document photo.

This repository shows one way to add ekyc customer onboarding to a Linux (Python ID OCR) project with FaceOnLive.

## Getting started

1. Download the SDK files from [ID-Card-Passport-Recognition-SDK-Linux releases](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Linux/releases).
2. Request a license key from [FaceOnLive](https://solutions.faceonlive.si) and keep it out of source control.
3. Add the SDK following the integration guide in [ID-Card-Passport-Recognition-SDK-Linux](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Linux).
4. Start the on-premise SDK service on port 8082, activate it with your license, then start this backend and open `frontend/index.html` in a browser.

Tip: Test with sample documents you have permission to use, never real customer IDs.

## Key features

- Remote account opening with a live selfie check
- Matching the selfie against the ID card or passport photo
- Blocking printed photos, screen replays and masks
- Built on the [FaceOnLive SDK](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Linux), written in Python
- Includes a browser capture page in `frontend/` and a backend in Python

## What you need

- Python 3
- Linux
- The FaceOnLive ID Card and Passport package

## See also

- [Face Recognition SDK](https://solutions.faceonlive.si)
- [Face Liveness Detection SDK](https://solutions.faceonlive.si)
- [ID Card and Passport Recognition SDK](https://solutions.faceonlive.si)

## What's inside

```
ekyc-onboarding-sample-linux-id-ocr/
├── README.md
├── .gitignore
├── app.py
├── requirements.txt
├── frontend/index.html
├── frontend/styles.css
└── frontend/app.js
```

## Security and privacy

- Never commit license keys, secrets or customer images.
- Test liveness and matching with consented test data only.

Personal test project for the FaceOnLive SDK. The SDK itself is documented in [ID-Card-Passport-Recognition-SDK-Linux](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Linux).
