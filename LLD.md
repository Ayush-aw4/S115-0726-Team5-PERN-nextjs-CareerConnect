# Low-Level Design (LLD) — CareerConnect

## 1. Repository-Level Modules
Adapt this table to the actual folder structure:
| Module | Responsibility |
|---|---|
| Next.js app | Pages, layouts and frontend navigation |
| UI components | Reusable interface elements |
| Server/API layer | Request handling and business logic |
| Validation | Validate user input at boundaries |
| Authentication | Sign-in, session and access control (if implemented) |
| Database client | Connect application logic to PostgreSQL through the actual ORM/client |
| Realtime layer | Socket events and connection lifecycle (if implemented) |
| Configuration | Environment variables and runtime configuration |

## 2. Request Lifecycle
1. User interacts with a Next.js page/component.
2. Client submits a request to the implemented server route/API.
3. Server validates input and checks authentication/authorization where required.
4. Business logic executes.
5. Data layer reads or writes persistent data if needed.
6. Server returns a structured response.
7. UI updates success, loading or error state.

## 3. Data Design
Create an ER diagram from the actual schema. For every table/model document:
- Name and purpose.
- Primary key and foreign keys.
- Required/optional fields.
- Unique constraints and indexes.
- Relationships and deletion behavior.

Do not add speculative entities. Use the repository's Prisma schema or SQL migrations as the source of truth.

## 4. API Design
For each implemented endpoint, record:
- HTTP method and path.
- Authentication requirement.
- Request body/query parameters.
- Validation rules.
- Success response.
- Error responses and status codes.

## 5. Authentication / Realtime
If NextAuth is used, document configured providers, session strategy, callbacks and protected routes. If Socket.IO is used, document event names, payload schemas, authorization and disconnect handling. Remove these sections if the features are not present.

## 6. Security
- Never commit `.env` files or secrets.
- Validate and sanitize user input.
- Enforce authorization on the server, not only in the UI.
- Use least-privilege database credentials.
- Apply rate limiting to sensitive endpoints where appropriate.

## 7. Tests
- Validation and business-logic unit tests.
- API integration tests.
- Authentication and authorization tests.
- Database integration tests.
- UI flow tests for core user journeys.
- Realtime tests if Socket.IO is implemented.

## 8. Deployment
Document actual frontend/backend hosting, build commands, environment variables, database migration procedure and rollback approach. The resume confirms frontend deployment on Vercel only.
