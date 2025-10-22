This diagram shows how the SkillSwap app is built and how its parts work together.
Client (Frontend):
The web app runs in the browser using Flutter Web (Dart).
It handles everything the user sees — like logging in, browsing skills, chatting, and leaving feedback.
API Layer (Backend):
Uses Firebase Cloud Functions to process requests from the app.
It checks logins, validates data, and sends information between the app and the database.
Application Services:
These are parts of the app logic that keep everything organized:
AuthService → handles login and signup
SkillService → manages user skills
MatchService → finds skill matches between users
NotificationService → sends updates or messages
Data Layer (Database):
Uses Firebase Firestore to store all data like users, skills, and chats.
Firebase Storage is used for images and profile pictures.
External APIs / Tools:
OpenAI API / Pinecone → optional AI tools to improve matching or search.
SendGrid → sends emails and notifications.
Google Places API → optional tool for finding local skill swaps.
Build & Deployment:
The app uses Firebase Hosting and GitHub Actions for deployment.
Changes pushed to GitHub automatically update the live version.

<img width="708" height="689" alt="Capture" src="https://github.com/user-attachments/assets/8de2476d-06fe-4856-9a9a-4da3927e5ced" />
