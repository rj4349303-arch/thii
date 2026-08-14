# Thittam.ai - Tamil Government Scheme Discovery and Guidance Bot

Thittam.ai is a **Tamil-only AI-powered Government Scheme Discovery and Guidance Bot for users in Tamil Nadu, India**.
The bot helps users discover welfare, education, agricultural, housing, business, and financial assistance schemes relevant to them based on their profile.

---

## 1. Project Overview

Thittam.ai enables users to navigate complex government welfare programs by:
- Greeting them and interacting with them in **simple, natural Tamil**.
- Sequentially collecting demographic and socio-economic profiling details.
- Querying a database of verified schemes (State, Central, and District level).
- Displaying matching scores and explainable eligibility determinations.
- Using Gemini to explain schemes, summarize documents, and resolve queries without fabricating details.

---

## 2. Key Features

- **Profile Collection**: Sequentially collects Name, Age, Gender, District, Locality (Rural/Urban), Education, Occupation, and Income.
- **Scheme Level & Domain Filters**: Search local district schemes, Tamil Nadu State schemes, Central government schemes, or all. Filter across 14 domains.
- **Deterministic & Gemini-Assisted Matching**: Uses strict demographic criteria first, then aids matching with LLM context checks.
- **Tamil Scheme Explanations**: Converts complex schemes into simple Tamil summaries, explaining eligibility, benefits, required documents, application steps, and official links.
- **Profile Deletion / Privacy Notice**: Provides complete compliance notices and allows users to wipe their profiles.
- **Admin Management**: Secured admin CLI or options for updating scheme databases.

---

## 3. Project Architecture

The project is structured following a clean, modular architecture:

```
/src
  /bot
    bot.ts           # Bot client instantiation & configuration
    handlers.ts      # Command, message, and callback routing
    keyboards.ts     # Definition of inline callback buttons
    messages.ts      # Static Tamil string literals
  /ai
    gemini.ts        # Gemini AI client integration
    prompts.ts       # Structured system prompts and instructions
    matching.ts      # Gemini-assisted scheme compatibility logic
  /database
    client.ts        # Prisma ORM client setup
    repositories/    # DB queries separated by entity (User, Schemes)
  /services
    userService.ts   # User profile storage and manipulation
    schemeService.ts # Scheme CRUD and retrieval
    profileService.ts# Profile collection routing
    matchingService.ts # Core logic to filter and match schemes
  /state
    conversationState.ts # Conversation state machine (e.g. ASK_NAME, ASK_AGE)
  /validation
    profileSchemas.ts # Zod profiling validation schemas
  /utils
    logger.ts        # Redaction-aware logger
    errors.ts        # Custom AppError classes
  /config
    env.ts           # Config validator & loader
  server.ts          # Express keep-alive and health-check webserver
  index.ts           # Main bootstrap file
/prisma
  schema.prisma      # Prisma schema file
  seed.ts            # Local database seeding script
/data
  schemes.example.json # Scheme seed dataset
```

---

## 4. Prerequisites

To run this application locally, you need:
- [Node.js](https://nodejs.org/) (v18.x or above)
- [NPM](https://www.npmjs.com/) (v9.x or above)
- [PostgreSQL](https://www.postgresql.org/) (v14 or above)
- A Telegram bot account (created via BotFather)
- A Gemini API key (via Google AI Studio)

---

## 5. BotFather Setup

1. Open Telegram and search for [@BotFather](https://t.me/BotFather).
2. Start the chat and send `/newbot`.
3. Enter a display name: `Thittam.ai`.
4. Enter a unique username ending in bot: e.g., `ThittamAI_bot`.
5. Copy the generated API Token (looks like `8765766420:AAF1nKK...`).

---

## 6. Gemini API Setup

1. Go to the [Google AI Studio](https://aistudio.google.com/).
2. Click **Get API key** and create a API key.
3. Copy the API key to place in your environment files.

---

## 7. Database Setup

1. Install PostgreSQL and create a database named `thittam_db`.
2. Configure your connection string in `.env`.
3. Push the schema to the database:
   ```bash
   npx prisma db push
   ```
4. Seed the initial database with verified schemes:
   ```bash
   npx ts-node prisma/seed.ts
   ```

---

## 8. Environment Variables

Create a `.env` file in the root directory based on `.env.example`:

```env
PORT=3000
NODE_ENV=development
TELEGRAM_BOT_TOKEN=8765766420:AAF1nKKbOKCD67whSeb0ZMXV-3161TTxlNw
USE_WEBHOOK=false
GEMINI_API_KEY=your_gemini_api_key
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/thittam_db?schema=public
DIRECT_URL=postgresql://postgres:postgres@localhost:5432/thittam_db?schema=public
ADMIN_TELEGRAM_IDS=123456789
```

---

## 9. Local Development

To run the application locally:

1. Install dependencies:
   ```bash
   npm install --legacy-peer-deps
   ```
2. Start the development server (uses `nodemon` & `ts-node`):
   ```bash
   npm run dev
   ```
3. The Express health server runs at `http://localhost:3000/health`.

To build the TypeScript files for production:
```bash
npm run build
npm start
```

---

## 10. Testing

Automated tests are located under `/tests`. You can execute tests using:
```bash
npm test
```

---

## 11. Deployment

### Render / Railway / Google Cloud Run
1. Commit all files (excluding `.env`, `/dist`, `node_modules`).
2. Link the repository to your host.
3. Configure the environment variables.
4. If deploying on Cloud Run, ensure `USE_WEBHOOK` is set to `true` and configure the callback URL to handle webhook callbacks.

---

## 12. Security & Privacy

- **SQL Injection**: Prevented using Prisma ORM parameterized queries.
- **Secrets Redaction**: Logs are filtered to redact API tokens and bot secrets automatically.
- **Privacy Notice**: Displayed to the user upon request.
- **Data Deletion**: Users can type `/cancel` or `/restart` to reset and delete state.

---

## 13. Scheme Data Format

A scheme entry follows this schema format:

```json
{
  "schemeName": "அரசு நலத்திட்டம்",
  "officialName": "Official Scheme Name",
  "level": "STATE",
  "state": "Tamil Nadu",
  "department": "Agriculture",
  "domain": "Agriculture",
  "description": "Scheme description text...",
  "benefits": ["Benefit 1", "Benefit 2"],
  "eligibility": {
    "occupations": ["Farmer"],
    "incomeLimit": 150000
  },
  "documents": ["Aadhaar Card"],
  "applicationSteps": ["1. Submit form"],
  "officialWebsite": "https://agri.tn.gov.in",
  "officialSource": "Source details"
}
```

---

## 14. Troubleshooting

- **Bot not responding**: Verify `TELEGRAM_BOT_TOKEN` is correct and that the server logs do not show `polling_error`.
- **Database Connection Refused**: Make sure your PostgreSQL server is up and listening on port `5432`, and the `DATABASE_URL` username and password match your setup.
