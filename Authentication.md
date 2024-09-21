## Overview

The platform uses phone number-based authentication to ensure a secure and user-friendly login process. Users verify their accounts using a one-time passcode (OTP) sent via SMS during registration and login. This method ensures the authenticity of users while maintaining simplicity in the registration process.

## Key Technologies

1. **Eskiz.uz API**: This service is used for sending OTPs via SMS to users' phone numbers. The integration with Eskiz.uz ensures that users receive verification codes quickly and securely.

2. **Node.js & Express**: The backend logic for authentication is handled using Node.js and Express. These technologies manage the user authentication flow, including sending OTP requests to Eskiz.uz, verifying user input, and securely handling session management.

3. **JWT (JSON Web Tokens)**: JWT is used for session management. Once a user is authenticated, a JWT is generated and stored securely on the client-side (typically in local storage or a cookie). This token is used for subsequent requests to ensure the user remains logged in.

## Authentication Flow

1. **User Registration**:
   - The user enters their phone number during registration.
   - The backend calls the **Eskiz.uz API** to send a verification code (OTP) to the entered phone number.
   - The user enters the OTP, and the backend verifies it.
   - Upon successful verification, the user’s account is registered, and a **JWT** is issued, allowing the user to stay logged in.

2. **User Login**:
   - The user enters their registered phone number.
   - The **Eskiz.uz API** is called again to send an OTP to the phone number.
   - The user enters the OTP for verification.
   - Once verified, a **JWT** is issued, and the user is logged in to their account.

3. **JWT-Based Session**:
   - After a successful login, the **JWT** is stored on the client side and included in every subsequent API request.
   - The backend verifies the JWT on every request to ensure that the user is authenticated before accessing protected routes or data.
   - When the user logs out, the JWT is invalidated.

## Security Considerations

1. **OTP Expiration**: The OTPs sent via **Eskiz.uz** expire after a short period (e.g., 5 minutes) to minimize the risk of unauthorized access.
2. **Rate Limiting**: The system includes rate-limiting mechanisms to prevent brute-force attacks by limiting the number of OTP requests from a single phone number or IP address.
3. **Secure Storage of JWT**: JWTs are securely stored on the client side (in HttpOnly cookies or secure storage) to protect against cross-site scripting (XSS) attacks.

## Examples of Use

- **Registration**: A user signs up with their phone number, receives an OTP via SMS through **Eskiz.uz**, enters it into the platform, and completes registration. A **JWT** is issued for future session management.
  
- **Login**: A returning user enters their phone number, receives an OTP via SMS, and logs in after verification. The session is managed using **JWT** until the user logs out or the session expires.

- **Session Management**: After logging in, the user’s session remains active as long as the **JWT** is valid. The JWT is passed along with every API request to authenticate the user.

---

[Back to Home](./Home)
