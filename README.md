# Local Mental Health Finder

A React and Express prototype for finding nearby mental health resources and saving events to Google Calendar.

[Search screen](screenshots/search.png) · [Example results](screenshots/searchresult.png) · [Calendar form](screenshots/event.png)

## How it works

- **Search.** The [search form](frontend/src/components/TherapistSearch.jsx) sends a location and a short description to [Express](backend/routes/recommendation.js). The server retrieves local listings from Yelp and uses OpenAI to summarize them.
- **Conversation.** The [chat route](backend/routes/chatbot.js) handles follow-up messages and can look up local resources.
- **Calendar.** The [calendar route](backend/routes/calendar.js) uses Google OAuth to create an event in the signed-in user's calendar. Users arrange appointments directly with providers.

This is a software demo. Use fictional examples and a test account. Requests can send text and location details to external services.

## Run locally

Use Node.js 22.12 or later and npm. The interface can be previewed without provider credentials. Live searches, chat and calendar actions require the relevant API credentials.

```bash
git clone https://github.com/jadenmoon27/local-mental-health-finder.git
cd local-mental-health-finder
npm ci --prefix backend
npm ci --prefix frontend
```

Create `frontend/.env.local` with the local server address.

```dotenv
VITE_API_BASE_URL=http://localhost:3001
```

For live integrations, set the following values in `backend/.env`. Register the callback URL below with your Google OAuth client. Keep credentials on the server and out of version control.

```dotenv
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_REDIRECT_URI=http://localhost:3001/calendar/oauth2callback
FRONTEND_BASE_URL=http://localhost:5173
YELP_API_KEY=
OPENAI_API_KEY=
```

From the repository root, start the server in one terminal.

```bash
npm run dev --prefix backend
```

[Check the server](http://localhost:3001/). It should respond with `Server is running`. In a second terminal, start the interface and open [localhost:5173](http://localhost:5173/).

```bash
npm run dev --prefix frontend
```

To check the production build, run `npm run build --prefix frontend`. The generated files go in `frontend/dist/`.

## License

MIT License © 2025 [Jaden Moon](https://github.com/jadenmoon27)
