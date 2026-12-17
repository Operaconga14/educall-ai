# Project: EduCall AI — AI-Powered School Voice Assistant
Act as a senior Python backend engineer, AI engineer, and software architect. Your task is to design and implement a production-quality backend for **EduCall AI**, an AI-powered voice assistant that allows parents and guardians to interact with schools through ordinary telephone calls.

Build the backend using Python 3.13, FastAPI, Tortoise ORM, PostgreSQL (Supabase), Groq, and Twilio Programmable Voice.

Do not build a chatbot-only application. The primary purpose is to create a voice-first AI agent that can answer school enquiries, retrieve school information, provide fee details, handle admission enquiries, and register students through natural voice conversations.

The application must be modular, maintainable, asynchronous where appropriate, secure, and easy to extend.

---

# 1. Technology Stack
Use the following technologies:

### Core backend

- Python 3.13
- FastAPI
- Uvicorn with standard extras
- Pydantic v2
- Pydantic Settings
- Python-dotenv

### Database

- Supabase PostgreSQL
- Tortoise ORM
- Aerich for database migrations
- asyncpg as the PostgreSQL driver where required by the ORM configuration

### AI integration

- Groq API
- Official Groq Python SDK
- An AI agent architecture with tool/function calling
- Configurable LLM model through environment variables

### Telephony and voice

- Twilio Python SDK
- Twilio Programmable Voice
- TwiML for call control
- Twilio Media Streams integration through WebSockets as an extensible voice capability
- Speech-to-text and text-to-speech provider abstractions
Do not assume that an LLM API automatically provides speech recognition and speech synthesis. Implement separate interfaces for STT and TTS providers.

For the initial MVP, use Twilio's speech-gathering and voice-response capabilities where appropriate. Keep the architecture ready for bidirectional Media Streams and a more natural real-time voice experience.

### Other necessary libraries

- HTTPX for asynchronous HTTP requests
- WebSockets for streaming
- Python-multipart where required
- Tenacity for controlled retries
- Structlog or standard Python logging for structured logs
- Pytest
- Pytest-asyncio
- Ruff for linting and formatting
Avoid unnecessary dependencies.

---

# 2. Project Architecture
Create a clean modular architecture.

Use this proposed structure as a starting point and improve it where necessary:

```
educall-ai-backend/
│
├── app/
│   ├── main.py
│   │
│   ├── core/
│   │   ├── config.py
│   │   ├── database.py
│   │   ├── logging.py
│   │   ├── security.py
│   │   └── exceptions.py
│   │
│   ├── models/
│   │   ├── __init__.py
│   │   ├── school.py
│   │   ├── school_contact.py
│   │   ├── school_class.py
│   │   ├── school_fee.py
│   │   ├── admission_requirement.py
│   │   ├── parent.py
│   │   ├── student.py
│   │   ├── student_registration.py
│   │   ├── call_session.py
│   │   └── conversation_message.py
│   │
│   ├── schemas/
│   │   ├── school.py
│   │   ├── parent.py
│   │   ├── student.py
│   │   ├── registration.py
│   │   ├── call.py
│   │   └── conversation.py
│   │
│   ├── repositories/
│   │   ├── school_repository.py
│   │   ├── parent_repository.py
│   │   ├── student_repository.py
│   │   ├── registration_repository.py
│   │   └── call_repository.py
│   │
│   ├── services/
│   │   ├── school_service.py
│   │   ├── parent_service.py
│   │   ├── student_service.py
│   │   ├── registration_service.py
│   │   ├── call_service.py
│   │   └── conversation_service.py
│   │
│   ├── ai/
│   │   ├── agent.py
│   │   ├── groq_client.py
│   │   ├── prompts.py
│   │   ├── tools.py
│   │   ├── intent_classifier.py
│   │   └── response_handler.py
│   │
│   ├── voice/
│   │   ├── twilio_client.py
│   │   ├── twiml_handler.py
│   │   ├── speech_to_text.py
│   │   ├── text_to_speech.py
│   │   ├── media_stream.py
│   │   └── audio_utils.py
│   │
│   ├── api/
│   │   └── v1/
│   │       ├── router.py
│   │       └── endpoints/
│   │           ├── health.py
│   │           ├── schools.py
│   │           ├── parents.py
│   │           ├── students.py
│   │           ├── registrations.py
│   │           ├── calls.py
│   │           └── twilio_webhooks.py
│   │
│   ├── middleware/
│   │   ├── request_logging.py
│   │   └── security.py
│   │
│   └── utils/
│       ├── phone_numbers.py
│       └── validators.py
│
├── tests/
│   ├── test_health.py
│   ├── test_schools.py
│   ├── test_registrations.py
│   ├── test_ai_agent.py
│   └── test_twilio_webhooks.py
│
├── migrations/
├── .env.example
├── .gitignore
├── aerich.ini
├── pyproject.toml
├── README.md
└── requirements.txt
```
Important architectural requirements:

- Keep one database model per file.
- Separate API routes, business logic, repositories, and database models.
- Use dependency injection where appropriate.
- Use asynchronous database and HTTP operations.
- Avoid circular imports.
- Avoid giant files and unnecessary abstractions.
- Use proper typing and descriptive names.
- Keep secrets out of source code.

---

# 3. Database Design
Use PostgreSQL through Supabase.

Implement the following models with appropriate fields, relationships, constraints, indexes, and timestamps.

### School
Fields:

- id
- name
- slug
- description
- email
- phone_number
- address
- state
- country
- website
- operating_hours
- is_active
- created_at
- updated_at

### SchoolContact
Fields:

- id
- school_id
- contact_name
- role
- phone_number
- email

### SchoolClass
Fields:

- id
- school_id
- name
- level
- description
- is_active

### SchoolFee
Fields:

- id
- school_id
- class_id
- academic_session
- term
- amount
- currency
- additional_charges
- description
- is_active

### AdmissionRequirement
Fields:

- id
- school_id
- class_id (nullable when applicable to all classes)
- title
- description
- is_required

### Parent
Fields:

- id
- full_name
- phone_number
- email (optional)
- created_at
- updated_at

### Student
Fields:

- id
- school_id
- parent_id
- first_name
- last_name
- middle_name (optional)
- date_of_birth
- gender
- class_id
- created_at
- updated_at

### StudentRegistration
Fields:

- id
- school_id
- parent_id
- student_id (nullable until approved and created)
- registration_reference
- registration_status
- academic_session
- submitted_at
- confirmed_at
- created_at
- updated_at
Registration statuses should include:

- pending_confirmation
- confirmed
- submitted
- approved
- rejected
- cancelled

### CallSession
Fields:

- id
- twilio_call_sid
- caller_phone_number
- school_id
- parent_id (nullable)
- call_status
- started_at
- ended_at
- duration
- conversation_summary
- created_at

### ConversationMessage
Fields:

- id
- call_session_id
- role
- content
- intent
- created_at
Use appropriate foreign keys and deletion policies. Prevent duplicate student registrations where appropriate.

Use Aerich to manage migrations. Do not rely on automatic schema generation in production.

---

# 4. AI Agent Architecture
Create an AI agent that acts as a school administrative assistant.

The agent must use Groq as its LLM provider.

The AI must not simply generate answers from its training knowledge. It must retrieve relevant information from the database using backend tools.

Implement these AI tools:

1. get_school_information()
2. get_school_contact_details()
3. get_school_operating_hours()
4. get_available_classes()
5. get_school_fees()
6. get_admission_requirements()
7. get_registration_status()
8. initiate_student_registration()
9. confirm_student_registration()
10. cancel_student_registration()
The agent should:

- Identify the parent's intent.
- Determine which school the parent is enquiring about.
- Retrieve accurate information from the database.
- Ask follow-up questions when information is missing.
- Never invent school fees, admission requirements, dates, or contact details.
- Clearly explain when information is unavailable.
- Keep spoken responses short, natural, and conversational.
- Handle interruptions and unclear responses gracefully where supported by the voice interface.
- Maintain conversation context during each call.
Create a configurable system prompt in `ai/prompts.py`.

The agent should communicate in clear, natural English suitable for Nigerian parents. Keep the architecture extensible for Nigerian English and additional Nigerian languages.

---

# 5. Student Registration Through Voice
This is one of the most important features.

A parent must be able to register a child through a telephone conversation.

Example conversation:

AI:
"Welcome to EduCall AI. How can I help you today?"

Parent:
"I want to register my child."

AI:
"Certainly. May I have your full name?"

The AI collects:

- Parent's full name
- Parent's phone number
- Student's first name
- Student's last name
- Student's middle name (optional)
- Student's date of birth
- Student's gender
- Desired class
- Academic session
The AI must validate collected information.

### Mandatory confirmation workflow
Never create a student record immediately after collecting the information.

The process must be:

1. Collect the parent's information.
2. Collect the student's information.
3. Validate all required fields.
4. Read the complete registration details back to the parent.
5. Ask the parent to explicitly confirm.
6. Only after confirmation, create the student and registration records.
7. Generate a unique registration reference.
8. Tell the parent that the registration has been submitted successfully.
If the parent says no:

- Do not create the student record.
- Ask what information should be corrected.
- Allow the parent to cancel the registration.
Use database transactions to prevent partial registrations and duplicate records.

Never treat silence, an unclear response, or an ambiguous answer as confirmation.

---

# 6. Twilio Programmable Voice Integration
Integrate Twilio Programmable Voice.

The US Twilio phone number will act as the public telephone number for EduCall AI.

Parents call this number to interact with the AI.

Implement:

### Incoming call webhook
Endpoint:
POST /api/v1/twilio/voice/incoming

Responsibilities:

- Receive Twilio incoming-call webhook requests.
- Validate Twilio request signatures in production.
- Extract CallSid and caller number.
- Create a call session.
- Return valid TwiML.
- Start the voice interaction.

### Speech interaction endpoint
Endpoint:
POST /api/v1/twilio/voice/respond

Responsibilities:

- Receive speech input from Twilio.
- Process the parent's request.
- Send the recognized text to the AI agent.
- Execute the relevant backend tools.
- Generate a concise spoken response.
- Return valid TwiML to continue the conversation.

### Call status endpoint
Endpoint:
POST /api/v1/twilio/voice/status

Responsibilities:

- Receive call status callbacks.
- Update call session status.
- Record call start and end times.
- Store call duration.
- Finalize the conversation summary when appropriate.

### Media Streams
Create a modular WebSocket endpoint for future bidirectional Twilio Media Streams support.

Endpoint:
/api/v1/twilio/voice/stream

Implement the architecture so that the real-time audio pipeline can eventually support:

- Incoming Twilio audio.
- Audio decoding.
- Speech recognition.
- AI response generation.
- Text-to-speech.
- Outgoing audio playback.
Do not pretend that a normal HTTP webhook is equivalent to a bidirectional real-time audio stream.

Keep the initial TwiML-based interaction functional independently of the advanced Media Streams implementation.

Important: Trial account restrictions may prevent calls from unverified Nigerian numbers. Do not make the backend depend on successful live telephone verification. All voice functionality must be testable using mocked Twilio requests and local API calls.

---

# 7. API Endpoints
Implement versioned REST APIs.

### Health

- GET /health
- GET /api/v1/health

### Schools

- GET /api/v1/schools
- POST /api/v1/schools
- GET /api/v1/schools/{school_id}
- PATCH /api/v1/schools/{school_id}

### School information

- GET /api/v1/schools/{school_id}/classes
- GET /api/v1/schools/{school_id}/fees
- GET /api/v1/schools/{school_id}/admissions
- GET /api/v1/schools/{school_id}/contacts

### Parents

- POST /api/v1/parents
- GET /api/v1/parents/{parent_id}
- GET /api/v1/parents/phone/{phone_number}

### Students

- POST /api/v1/students
- GET /api/v1/students/{student_id}
- GET /api/v1/parents/{parent_id}/students

### Registration

- POST /api/v1/registrations
- GET /api/v1/registrations/{registration_id}
- GET /api/v1/registrations/reference/{reference}
- POST /api/v1/registrations/{registration_id}/confirm
- POST /api/v1/registrations/{registration_id}/cancel

### AI

- POST /api/v1/ai/chat
- POST /api/v1/ai/agent/execute
These endpoints should support local development and automated testing, even without a live Twilio call.

---

# 8. Security and Reliability
Implement:

- Environment-based configuration.
- Twilio webhook signature validation.
- Input validation using Pydantic.
- Request timeouts.
- Controlled retries for transient external service errors.
- Safe error handling.
- Structured logging.
- Database transactions.
- Basic rate limiting where appropriate.
- Protection against duplicate webhook processing.
- Secrets and API keys must never appear in logs.
- Avoid storing unnecessary sensitive information in conversation transcripts.
Never expose raw database errors or API credentials to callers.

Design for multiple schools. A call session must be associated with the correct school, and database queries must always respect school boundaries.

---

# 9. Environment Configuration
Create `.env.example` containing:

```
APP_NAME=EduCall AI
APP_ENV=development
DEBUG=true
API_V1_PREFIX=/api/v1

DATABASE_URL=postgresql://USER:PASSWORD@HOST:PORT/DATABASE

GROQ_API_KEY=
GROQ_MODEL=

TWILIO_ACCOUNT_SID=
TWILIO_AUTH_TOKEN=
TWILIO_PHONE_NUMBER=

TWILIO_VALIDATE_SIGNATURE=false
TWILIO_PUBLIC_BASE_URL=

DEFAULT_SCHOOL_ID=

LOG_LEVEL=INFO
```
Use Pydantic Settings to load and validate environment configuration.

Never commit the real `.env` file.

Ensure the database configuration works with the Supabase PostgreSQL connection string and supports the appropriate SSL configuration.

Do not hardcode model names, phone numbers, school information, credentials, or connection strings.

---

# 10. Testing
Write automated tests for:

- Application startup.
- Health endpoints.
- Database connectivity.
- School information retrieval.
- School fee retrieval.
- Admission requirement retrieval.
- Parent creation.
- Student registration.
- Registration confirmation.
- Registration cancellation.
- AI tool execution.
- Groq integration using mocks.
- Twilio incoming webhook using mocked requests.
- Twilio signature validation.
- Call status callbacks.
The registration tests must verify that a student cannot be created before explicit confirmation.

The Twilio tests must not require a real telephone call or paid Twilio balance.

---

# 11. Development Instructions
Follow this implementation process strictly.

PHASE 1:

- Inspect the existing repository.
- Identify existing code and dependencies.
- Preserve working files and functionality.
- Do not overwrite an existing FastAPI application without inspecting it.
- Set up the project dependencies and configuration.
PHASE 2:

- Configure Supabase PostgreSQL.
- Implement Tortoise ORM.
- Create database models.
- Configure Aerich.
- Create and test the initial migrations.
PHASE 3:

- Implement repositories and services.
- Implement school, parent, student, and registration APIs.
- Test database operations.
PHASE 4:

- Integrate Groq.
- Implement the AI agent and its tools.
- Connect the agent to database services.
- Test school enquiries and registration conversations.
PHASE 5:

- Implement Twilio Programmable Voice webhooks.
- Implement TwiML speech interaction.
- Implement call status tracking.
- Create the Media Streams WebSocket foundation.
PHASE 6:

- Write automated tests.
- Fix errors.
- Update README.md.
- Provide exact installation, configuration, migration, and startup instructions.
Do not generate the entire application in one enormous code block.

Implement the project incrementally, creating actual files in the repository.

After each phase:

1. Explain what was implemented.
2. List the files created or modified.
3. Run relevant tests.
4. Fix errors before moving to the next phase.
5. Explain any environment variables or manual configuration required.
Do not claim a feature is complete if it has not been implemented and tested.

---

# 12. Expected Final Result
At the end, I should have:

1. A working FastAPI backend.
2. A properly configured Supabase PostgreSQL database.
3. Tortoise ORM models and Aerich migrations.
4. Functional school information APIs.
5. An AI agent powered by Groq.
6. AI tools connected to real database operations.
7. Voice-based school enquiry functionality.
8. Voice-based student registration with explicit parent confirmation.
9. Twilio Programmable Voice webhook integration.
10. A foundation for bidirectional Media Streams.
11. Automated tests.
12. A complete README with setup and deployment instructions.
The backend must be genuinely functional, not a collection of placeholder files, mocked production services, or unfinished TODO comments.

Prioritize a working MVP first, then implement advanced features without compromising the core architecture.