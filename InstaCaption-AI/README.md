# InstaCaption AI
Open Innovation project 22. Instagram caption, hashtag and image-to-caption generator with animated glassmorphism UI, authentication, history, saved captions and CSV export.

## Run locally
1. Install Node.js 20+ and create a MongoDB Atlas database (or run local MongoDB).
2. Run `npm install` in this folder.
3. Copy `.env.example` to `.env` (`cp .env.example .env` on Mac, `Copy-Item .env.example .env` in PowerShell).
4. Set MONGODB_URI, a random JWT_SECRET of at least 32 characters, GEMINI_API_KEY and an available Gemini model. Get your key from https://aistudio.google.com/apikey. Never commit .env.
5. Run `npm start` and open http://localhost:8000.
6. Register, enter a description, generate, save, preview and export. Upload an image to test multimodal generation.

## Deploy
Push to GitHub, create a Render Node web service, build command `npm install`, start command `npm start`. Add the environment variables in Render. Configure Atlas network access for the deployment and use a dedicated database user. Check /api/health.

## Testing
JavaScript syntax checked. Live database and Gemini requests require your credentials and have not been tested here. Import the included Postman collection and set its token after login.

## AI disclosure
AI assisted in creating the source code and documentation. Review and test the project before submission.
