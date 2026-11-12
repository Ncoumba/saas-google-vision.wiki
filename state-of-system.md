## 1. Current System Status

**Status: Fully Functional — Core Requirements Completed**

The Google Cloud Vision SaaS application has been developed, deployed, and successfully tested.

The application allows users to upload an image through a browser, sends the image to a Node.js and Express backend, invokes Google Cloud Vision API for label detection, and displays the detected labels and confidence scores in a formatted HTML response.

The backend is deployed on Google App Engine Standard Environment.

## 2. Completed Features

| Feature | Status |
|---|---|
| HTML image-upload form | Working |
| Image upload using HTTP POST | Working |
| Node.js + Express backend | Working |
| Multer image upload handling | Working |
| Google Cloud Vision Label Detection | Working |
| Detected labels and confidence scores | Working |
| Formatted HTML response | Working |
| Google App Engine deployment | Completed |
| Public application access | Working |
| GitHub source code repository | Completed |

## 3. Testing Results

The application was tested locally and after deployment to Google App Engine.

An image named `C_01_21_000.png` was used to verify label detection.

The Vision API returned labels including:

- Soft drink — 94.6%
- Bottle — 92.3%
- Liquid — 92.1%
- Steel and tin cans — 91.3%
- Drink can — 91.1%

The test demonstrated that the application can process uploaded images and return meaningful labels with confidence scores.

Screenshots of the upload form and results are available on the **demonstration** Wiki page.

## 4. Deployment Issues Encountered

During deployment, we encountered several Google Cloud configuration issues.

**Issue 1 — Staging Bucket Permission**

The initial Google App Engine deployment failed because the App Engine service account lacked access to the staging storage bucket.

The issue was addressed by configuring the required Cloud Storage permissions.

**Issue 2 — Cloud Logging Permission**

Cloud Build reported that the service account lacked the Logs Writer role.

The required logging permission was granted to the service account.

**Issue 3 — Artifact Registry Access**

A subsequent Cloud Build attempt failed because the service account could not access the container image registry.

Artifact Registry permissions were updated, allowing the deployment to complete successfully.

## 5. Known Limitations

Although the core application is functional, the following limitations remain:

- Uploads are limited to 5 MB per image.
- Supported image formats are JPEG, PNG, and WebP.
- The application provides label detection, not detailed object localization or image classification training.
- Accuracy and confidence scores depend on Google Cloud Vision's predictions.
- The application requires Google Cloud services to remain enabled and available.
- The application does not currently include user authentication or persistent image storage.

The application is intended as an educational demonstration and has not been security-hardened for unrestricted production use.

## 6. Deployment Information

**Platform:** Google App Engine Standard Environment

**Region:** us-west2 (Los Angeles)

**Runtime:** Node.js 24

**Cloud Service:** Google Cloud Vision API — Label Detection

**Live application:**

https://project-59f684a4-3dd5-437a-bf6.wl.r.appspot.com/

**GitHub repository:**

https://github.com/Ncoumba/saas-google-vision

## 7. Final Assessment

The application meets the core technical requirements of the SaaS exercise.

It demonstrates successful integration between a browser-based HTML form, a Node.js and Express backend, Google Cloud Vision API, and Google App Engine hosting.

All major application features have been tested successfully. No unresolved issues are currently known that prevent the demonstrated image-upload and label-detection workflow from functioning.