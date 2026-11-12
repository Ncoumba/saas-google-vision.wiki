
## 1. Overview

This page demonstrates the functionality of our group's Google Cloud Vision SaaS application, developed using HTML, Node.js, Express, and Google Cloud Vision API.

Our application allows users to upload an image through a web browser and receive AI-generated labels with confidence percentages.

The application is deployed on Google App Engine Standard Environment.

**Live Application:** https://project-59f684a4-3dd5-437a-bf6.wl.r.appspot.com/

## 2. Screenshot 1 — Before Image Upload

The screenshot below shows the initial interface of our deployed application.

Users can select an image from their device using the **Choose File** button and submit it for analysis by clicking **Upload & Analyze**.

<img width="1470" height="837" alt="Screenshot 2026-11-10 at 11 28 22" src="https://github.com/user-attachments/assets/5e3bfa2c-3d3e-4106-8f26-841b8f48b67f" />



## 3. Screenshot 2 — After Image Analysis

After the user uploads an image, the Node.js and Express server receives the image data and sends it to Google Cloud Vision API for label detection.

Google Cloud Vision processes the image and returns label annotations. Our server then formats the results into an HTML page displaying the detected labels and their confidence percentages.

<img width="1460" height="841" alt="Screenshot 2026-11-10 at 11 28 37" src="https://github.com/user-attachments/assets/6ec25530-583f-42d7-ab7c-48c7f7213a5a" />




## 4. Example Detection Results

During testing, our group used an image named `C_01_21_000.png`.

The Google Cloud Vision API returned the following detected labels:

| Detected Label | Confidence |
|---|---|
| Soft drink | 94.6% |
| Bottle | 92.3% |
| Liquid | 92.1% |
| Steel and tin cans | 91.3% |
| Drink can | 91.1% |
| Aluminum can | 83.7% |

These results demonstrate that the application successfully recognizes visual elements in uploaded images and returns confidence scores.

## 5. Application Workflow

The demonstration follows these steps:

1. The user opens the deployed application in a web browser.
2. The user selects an image using the HTML upload form.
3. The browser sends the image to the Node.js and Express backend.
4. The server invokes Google Cloud Vision Label Detection.
5. Google Cloud Vision returns the detected labels and confidence scores.
6. The server generates an HTML response displaying the results.
7. The user can select another image for analysis.

## 6. Test Outcome

Our testing confirmed that the application can successfully:

- Accept image uploads through a browser.
- Send image data to the Express backend.
- Communicate with Google Cloud Vision API.
- Retrieve and process label annotations.
- Display detected labels with confidence percentages.
- Run as a publicly accessible application on Google App Engine.

**Overall Result: Successful**

The application meets the main functional requirements of the SaaS exercise.

## 7. Conclusion

This demonstration shows how our group integrated a browser-based HTML form, a Node.js and Express backend, Google Cloud Vision API, and Google App Engine into a working SaaS application.

The system provides a simple interface for cloud-based image analysis and returns results in a readable HTML format.