
## 1. Project Overview

Our group developed a Software as a Service (SaaS) web application that allows users to upload images and receive AI-generated labels through Google Cloud Vision API.

The application uses an HTML form for image uploads, a Node.js and Express backend for processing requests, and Google Cloud Vision for image analysis.

The server-side application is deployed to Google App Engine Standard Environment.

## 2. System Architecture

The application follows a client-server architecture:

**Browser (HTML Form) → Node.js/Express Server → Google Cloud Vision API → Express Server → HTML Results Page**

The browser sends the uploaded image to the server using an HTTP POST request. The server calls Google Cloud Vision, processes the returned label annotations, and generates an HTML response containing the detected labels and confidence scores.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| HTML | Creates the image-upload form |
| Node.js | Runs the server-side JavaScript |
| Express.js | Handles HTTP requests and responses |
| Multer | Processes uploaded image files |
| Google Cloud Vision API | Performs image label detection |
| Google App Engine | Hosts the application |
| GitHub | Stores source code and documentation |

## 4. Frontend — index.html

The frontend is stored in `public/index.html`.

The HTML form uses:

```html
<form action="/analyze" method="POST" enctype="multipart/form-data">
  <label for="pic">Choose an image:</label>
  <input type="file" id="pic" name="pic" accept="image/*" required>
  <button type="submit">Upload & Analyze</button>
</form>
```

The form allows users to select an image and submit it to the `/analyze` endpoint.

The `multipart/form-data` encoding allows the browser to send the image file to the server.

## 5. Backend — server.js

The backend is implemented using Node.js and Express.

The application imports Express, Multer, and the Google Cloud Vision client library.

```javascript
const express = require('express');
const multer = require('multer');
const vision = require('@google-cloud/vision');
```

Express creates the web server and handles HTTP requests.

Multer receives the uploaded images and stores them temporarily in memory.

The server limits uploaded files to 5 MB and accepts JPEG, PNG, and WebP image types.

### Image Upload Handling

The application uses an Express POST endpoint:

```javascript
app.post('/analyze', upload.single('pic'), async (req, res) => {
```

The `upload.single('pic')` middleware processes the image received from the HTML form.

### Google Cloud Vision Integration

The application creates a Google Cloud Vision client:

```javascript
const client = new vision.ImageAnnotatorClient();
```

It then sends image data to Google Cloud Vision:

```javascript
const [result] = await client.labelDetection({
  image: { content: req.file.buffer }
});
```

Google Cloud Vision analyzes the uploaded image and returns label annotations.

### Displaying Detection Results

The application extracts the detected labels:

```javascript
const labels = result.labelAnnotations || [];
```

Each label contains a description and confidence score.

The confidence score is converted into a percentage:

```javascript
const confidence = ((label.score || 0) * 100).toFixed(1);
```

Express then generates an HTML page listing the detected labels and their confidence percentages.

The application also handles missing files, unsupported image types, and API errors.

## 6. Google Cloud Authentication

During local development, Google Cloud CLI was installed and configured using:

```bash
gcloud init
gcloud auth application-default login
```

Application Default Credentials (ADC) allow the Google Cloud Vision client library to authenticate without embedding API keys directly into the source code.

When deployed to Google App Engine, the application uses Google Cloud service-account credentials.

## 7. Google App Engine Deployment

The application was deployed to Google App Engine Standard Environment in the `us-west2` region.

The `app.yaml` configuration specifies:

```yaml
runtime: nodejs24

env: standard

instance_class: F1

automatic_scaling:
  max_instances: 1
```

The `package.json` file contains a start script:

```json
"start": "node server.js"
```

This allows Google App Engine to start the Express server.

### Deployment Process

We used the Google Cloud CLI to configure and deploy the application:

```bash
gcloud init
gcloud app create
gcloud app deploy
gcloud app browse
```

During deployment, we encountered Cloud Build permission errors involving access to a staging storage bucket, Cloud Logging, and the container registry.

We investigated the Cloud Build logs and configured the necessary IAM permissions for the App Engine service account.

After resolving these issues, the application was successfully deployed.

## 8. Testing

The application was first tested locally at:

http://localhost:8080/

We verified that users could upload images and receive detected labels.

The application was subsequently deployed to Google App Engine and tested through its public URL.

**Live application:** https://project-59f684a4-3dd5-437a-bf6.wl.r.appspot.com/

## 9. Conclusion

This exercise demonstrates how a browser-based web application can integrate with a cloud-hosted AI service.

The application uses Google Cloud Vision API for image analysis, while Node.js and Express handle file uploads and responses.

Google App Engine provides the hosting environment, allowing users to access the SaaS application through a public website.