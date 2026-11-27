# resume-match
Fitcheck: AI Resume & Job Description Match Engine

Upload a PDF resume, paste a job description, and get a structured match report: matched and missing skills, ATS readability, a confidence score, and tailored bullet rewrites.

Results

Features
PDF parsing with Apache PDFBox.
Structured extraction via Claude tool use with a strict JSON schema: skills, years of experience, matched skills, missing keywords, match score, ATS score, rewrites.
Scanned and malformed PDFs handled gracefully: a text-quality confidence score, a fallback that sends the PDF to Claude to read visually, server-side validation, and a safe FAILED state instead of a UI crash.
Side-by-side view of matched (green) and missing (amber) skills, score gauges, copy buttons, and one-click export of improved bullets.
JWT accounts with analysis history per user.
Demo mode with keyword matching, no API key needed.


Architecture
PDF + job text, JWT
good text
poor or scanned
React
Spring Boot
PDFBox text + confidence
Claude tool use
Claude reads PDF visually
Validate and sanitise
PostgreSQL

Handling bad PDFs (the interesting part)
Extract text and compute a confidence heuristic (length and share of real characters).
Below 0.5, fall back to sending the PDF itself so Claude can read scans.
Validate and clamp every field from the model (scores 0-100, defaults for missing data, drop empty rewrites).
Anything unusable is stored as FAILED with a plain message; results under 0.6 confidence show a warning banner.
The frontend parses stored JSON inside try/catch, so bad data never crashes the page.

Tech stack

React 18 + Vite · Java 17 · Spring Boot 3.3 · Spring Security + JWT · PDFBox · PostgreSQL 16 · Claude API · Docker · GitHub Actions

Run with Docker (demo mode)
bash
cp .env.example .env        # Windows: copy .env.example .env
docker compose up --build

Open http://localhost:3002. For real Claude: DEMO_MODE=false and ANTHROPIC_API_KEY=sk-ant-... in .env.

Run without Docker
Create a PostgreSQL database resumematch and set the password in backend/src/main/resources/application.properties.

powershell
cd backend
$env:DEMO_MODE="true"
$env:JWT_SECRET="any-random-text-of-32-or-more-characters"
mvn spring-boot:run

3.bash
   cd frontend && npm install && npm run dev   # http://localhost:5173

API
Method	Endpoint	Description
POST	/api/auth/register, /api/auth/login	Returns a JWT
POST	/api/analyses	Multipart: file (PDF) + jobDescription
GET	/api/analyses	Your history
GET	/api/analyses/{id}	One analysis
Notes and limitations
Demo mode uses a built-in skill list and cannot read scanned PDFs.
With a real key, the strict-schema option can be turned off via anthropic.strict=false if your API plan rejects it.
Resume text is sent to an external API in real mode; tell users.
No rate limiting yet.
