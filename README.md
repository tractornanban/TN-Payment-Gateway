# UPI Redirect

A minimal GitHub Pages site that redirects a supplied, URL-encoded UPI payment URI directly to that URI. It has no payment form, gateway, backend, database, or external dependencies.

## Deploy to GitHub Pages

1. Create a **public** GitHub repository named `upi-redirect`.
2. Upload `index.html` and `README.md` to the repository root.
3. Open **Settings > Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and the `/ (root)` folder, then save/enable Pages.
6. After deployment, use `https://YOUR_USERNAME.github.io/upi-redirect/`.

## Link format

Pass the complete UPI URI as the URL-encoded `upi` query parameter. For example, encode:

```text
upi://pay?pa=merchant@okaxis&pn=ABC&am=100&cu=INR&tn=Payment
```

The resulting link has this form:

```text
https://YOUR_USERNAME.github.io/upi-redirect/?upi=upi%3A%2F%2Fpay%3Fpa%3Dmerchant%40okaxis%26pn%3DABC%26am%3D100%26cu%3DINR%26tn%3DPayment
```

The page reads `upi` with `URLSearchParams`, checks that it is a valid `upi://pay?...` URI with a non-empty `pa` payee parameter, and passes the original decoded value to `window.location.replace` without changing its payment parameters. A missing or invalid value displays **"Invalid UPI payment link."** and does not redirect elsewhere.

## Test

- **Valid URI:** Open the example link above on a device with a UPI app and verify that the URI is handed off without changing its parameters.
- **Special characters:** URL-encode the complete URI, including `&`, `@`, spaces, and any percent-encoded content inside the UPI URI. Verify that the decoded UPI URI is passed through unchanged.
- **Missing parameter:** Open `https://YOUR_USERNAME.github.io/upi-redirect/`; the page should display **"Invalid UPI payment link."**
- **Invalid URI/scheme:** Try `?upi=https%3A%2F%2Fexample.com` and `?upi=upi%3A%2F%2Fother%3Fpa%3Dmerchant%40okaxis`; each should display the same error and must not navigate.
- **Android:** Test the HTTPS link in Android Chrome and also open it from the Android PDF viewer. Android Chrome or the PDF viewer may block an automatic external-app launch; this direct redirect cannot guarantee that every device or app will launch a UPI app automatically.
