# Event-Driven TODO Application

A to-do app where tasks can have a reminder time. Creating, updating or deleting a task publishes an event to Kafka; a scheduler service picks those events up, tracks upcoming reminders and publishes a `TaskDue` event when one is due; a notification service consumes that and emails the user through SendGrid.

![Architectural Diagram](https://drive.google.com/uc?export=view&id=1zJQo7C7sPI-8jUsfY_qpQuglZfe7ezrB)

## Stack

- **API:** FastAPI, SQLAlchemy (SQLite), JWT auth with bcrypt password hashing
- **Events:** Kafka (`kafka-python`) with two topics: task events and task-due events
- **Email:** SendGrid
- **Client:** React (Vite), served by nginx in production
- **Deploy:** Docker Compose for the client and API

## How it works

```
React client ──► FastAPI ──► SQLite
                   │
                   └─ TaskCreated / TaskUpdated / TaskDeleted ──► Kafka (task topic)
                                                                    │
                                              SchedulerService ◄────┘
                                                   │  (checks reminders, publishes TaskDue)
                                                   ▼
                                            Kafka (task-due topic)
                                                   │
                                          NotificationService ──► SendGrid email
```

- The scheduler and notification services start inside the API process (FastAPI `lifespan`) and each consume their topic on a background thread with its own consumer group.
- The scheduler compares reminder times as timezone-aware UTC, falling back to UTC when a stored time has no timezone. Reminder emails show times in IST.
- Bad messages on a topic are skipped instead of crashing the consumer.

## API

| Method | Path | What it does |
|--------|------|--------------|
| POST | `/auth/register` | Create an account |
| POST | `/auth/login` | Get a JWT (OAuth2 password form) |
| GET | `/users/me` | Current user |
| POST | `/tasks/` | Create a task, optionally with `scheduled_time` |
| GET | `/tasks/` | List your tasks |
| GET | `/tasks/{id}` | Get one task |
| PUT | `/tasks/{id}` | Update a task |
| DELETE | `/tasks/{id}` | Delete a task |

Interactive docs are at `/docs` once the API is running.

## Run it locally

You need Docker, a running Kafka broker and a SendGrid API key.

Create `to-do/.env`:

```
VITE_BACKEND_URL=http://localhost:8000
SECRET_KEY=
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=60
DATABASE_URL=sqlite:///./todo.db
KAFKA_BOOTSTRAP_SERVERS=localhost:9092
KAFKA_TASK_TOPIC=task_topic
KAFKA_TASK_DUE_TOPIC=task_due_topic
SENDGRID_API_KEY=
SENDGRID_FROM_EMAIL=
SENDGRID_TEMPLATE_ID=
```

Then:

```bash
cd to-do
touch server/todo.db   # Compose mounts this file for SQLite
docker compose up --build
```

The client runs on `http://localhost:5173` and the API on `http://localhost:8000`. Kafka is not part of the Compose file, so point `KAFKA_BOOTSTRAP_SERVERS` at your own broker.

## Known limitations

- Upcoming reminders are held in the scheduler's memory, so reminders scheduled before a restart can be missed. Loading pending tasks from the database on startup would fix this.
- The API, scheduler and notifier share one process; splitting them into separate services is the natural next step.
