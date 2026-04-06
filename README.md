# Digital Licensing System (Prototype)

## 1. Project Statement

This repository is a **prototype digital licensing system** built with Laravel, Livewire, and Filament. The primary objective is to model how a modern licensing authority can digitize license-related citizen workflows while preserving administrative review controls.

In simple terms, this application helps drivers to:

- create and manage an account,
- apply for a new digital driving license,
- add an existing physical license to their account,
- view their digital license data,
- track penalties,
- receive notifications about submissions and approvals.

At the same time, it gives administrators and API operators tools to:

- review incoming applications,
- approve or reject submissions,
- issue licenses from approved requests,
- manage users, admin accounts, and API users,
- provide API endpoints protected by Sanctum and policy authorization.

This README is intentionally detailed and architecture-focused. It documents not only what exists but also how the pieces are connected, the mechanism behind each layer, and where the current prototype can be hardened for production.

---

## 2. Technology Stack and Runtime Context

The project is based on a Laravel 12 foundation and includes several ecosystem packages that shape the architecture:

- **PHP**: `^8.2`
- **Laravel Framework**: `^12.0`
- **Livewire**: `^3.7` (reactive forms and dashboard widgets)
- **Filament**: `~4.0` (admin panel, resources, table actions)
- **Laravel Sanctum**: `^4.0` (token/auth for API flows)
- **Bladewind**: `^3.2` (UI components, modal/notification helpers)

Build and development tooling:

- Vite for frontend assets (`resources/css`, `resources/js`)
- PHPUnit for testing (`tests/Unit`, `tests/Feature`)
- Laravel Dusk in dev dependencies for browser automation capability
- Composer scripts for setup, dev process, and test invocation

The architecture follows a classic Laravel layered shape with additions:

1. **Web user layer** (Blade + Livewire + session auth guard `web`)
2. **Admin layer** (Filament panel + guard `admin` + policy authorization)
3. **API user/token management layer** (session guard `web_api` for token console + Sanctum bearer tokens for API calls)
4. **Versioned API layer** (`/api/v1/*`) with policy checks and resource responses

---

## 3. Domain Overview: What the System Models

This prototype contains several domain entities:

- **User**: a citizen/driver account.
- **Application**: a request to obtain a license through the online workflow.
- **LicenseApplication**: a request to add/verify an already existing physical license.
- **License**: an active license record associated with a user.
- **Penalty**: violations/fines tied to a user.
- **Admin**: privileged users for moderation and administration in Filament.
- **ApiUser**: service/system identities used to generate and manage Sanctum tokens.

The high-level lifecycle is:

1. User registers and logs in.
2. User either applies online (`Application`) or submits license details (`LicenseApplication`).
3. Admin reviews in Filament.
4. Admin approves or rejects.
5. If a license-application is approved, a new `License` row is generated.
6. User sees updated dashboard and notifications.

This gives the prototype both citizen and operations perspectives, which is useful for architecture validation.

---

## 4. Request Flow and Core Architecture

### 4.1 Application bootstrap mechanism

The app bootstrap is configured in `bootstrap/app.php`:

- routes are attached for web, API, console, and health endpoint,
- middleware aliases are registered,
- unauthenticated redirect behavior is customized with request-aware logic.

Two custom middleware aliases are introduced:

- `form_checksubmission` → `PreventReSubmission`
- `license_resubmission` → `CheckLicenseResubmission`

Guest redirection is context-aware:

- users accessing token routes are redirected to the API token login route,
- all other guest paths are redirected to the main user login route.

This small customization is important because the system has multiple authentication experiences.

### 4.2 Routing mechanism

The system separates routes into:

- `routes/web.php` for browser-facing routes,
- `routes/api.php` for versioned JSON API endpoints,
- `routes/console.php` for artisan commands.

`web.php` defines:

- login/register route groups,
- public home page,
- authenticated user dashboard,
- authenticated Livewire application routes with re-submission checks,
- token console routes for API users.

`api.php` defines `/v1` endpoints grouped under `auth:sanctum` middleware for CRUD and state changes over applications, licenses, users, admins, api-users, and penalties.

### 4.3 Layered mechanism (practical perspective)

The system can be understood as four interacting layers:

1. **Presentation/UI layer**
	- Blade views and Livewire components for citizens,
	- Filament resources/pages for administrators.

2. **Controller/component orchestration layer**
	- standard Laravel controllers handle session login/register/token flows,
	- Livewire components orchestrate multi-step submissions.

3. **Domain/persistence layer**
	- Eloquent models map entities and relationships,
	- migrations define schema and constraints,
	- notifications capture business events.

4. **Security/authorization layer**
	- guards, middleware, policies, validations, CSRF, session regeneration,
	- Sanctum token issuance and API protection.

This separation is not strict DDD, but it is coherent and adequate for a prototype that validates platform behavior.

---

## 5. Folder-by-Folder Laravel Architecture Walkthrough

The user request asked to go through each Laravel folder and explain the mechanism and architecture. This section does exactly that.

## 5.1 Root files and their role

- `artisan`: CLI entry for Laravel commands.
- `composer.json`: package manifest (dependencies, scripts, autoload, setup pipeline).
- `package.json`: frontend dependency manifest (Vite and JS pipeline context).
- `phpunit.xml`: test environment configuration.
- `vite.config.js`: Vite build/runtime config for frontend assets.
- `README.md`: architecture and usage documentation (this file).

## 5.2 `app/`

This is the core application code.

### `app/Filament/`

Admin panel resources and custom pages are implemented here.

- `Pages/Settings.php`: admin self-service settings page allowing profile updates and password changes, including rate-limited action behavior and notification feedback.
- `Resources/*`: domain-specific admin CRUD and review interfaces:
  - `Applications`
  - `LicenseApplications`
  - `Users`
  - `Admins`
  - `ApiUsers`

Mechanism details:

- Resource classes define forms, tables, infolists, and pages.
- Table actions contain business transitions (`Approve`, `Reject`) and trigger notification side-effects.
- Page tabs segment records by status (`pending`, `approved`, `rejected`).
- Policy authorization hooks are embedded in actions (`->authorize(...)`) to enforce role-based controls at UI action level.

### `app/Http/`

Transport-layer mechanics for web/API controllers and custom middleware.

#### `Controllers/`

- `LoginController`: user login/logout with session regeneration.
- `RegisterController`: user registration, validation, image upload, duplicate checks.
- `UserDashboardController`: returns dashboard view.
- `ApiController`: session-auth token console for API users (login, token create, revoke, logout).

`Controllers/Api/v1/*` implement JSON CRUD and state actions over core models. Each controller uses `authorize(...)` calls and (for most) `auth:sanctum` middleware, connecting transport to policy layer.

#### `Middleware/`

- `PreventReSubmission`: blocks duplicate `Application` submissions by user.
- `CheckLicenseResubmission`: blocks duplicate `LicenseApplication` submissions.

These middleware classes act as business-process guardrails at route boundary level.

#### `Resources/`

- `PenaltyResource` transforms penalty data returned by API.

### `app/Livewire/`

Reactive citizen-facing interactions:

- `ApplyForm`: 3-step online application flow with per-step validation and medical report upload.
- `ApplyLicense`: 2-step physical license add flow with unique number and date validity checks.
- `PenaltyPanel`: paginated penalties panel scoped to logged-in user.
- `UserNotifications`: polling notification center and read-state updates.

Mechanism:

- State is maintained server-side per component.
- Validation rules are step-specific.
- Submission handlers persist records and trigger notifications.
- Polling provides near-real-time dashboard feedback.

### `app/Models/`

Entity mapping and relationships:

- `User` (Notifiable, Authenticatable)
- `Admin` (Filament user + role helper)
- `ApiUser` (Authenticatable + HasApiTokens)
- `Application`
- `LicenseApplication`
- `License`
- `Penalty`
- `ApiToken` (currently empty placeholder)

Important relationship examples:

- `User` has one `License`
- `User` has many `Penalty`
- `Application` belongs to `User`
- `LicenseApplication` belongs to `User`

### `app/Notifications/`

Domain event messaging:

- `ApplicationSubmited`
- `ApplicationApproved`
- `LicenseApplicationSubmit`
- `LicenseAddedNotification`

Delivery mechanisms:

- database notifications,
- custom SMS channel via `Notifications/Channels/Sms.php`.

The SMS channel posts to an external service endpoint using configured API key and logs failures.

### `app/Policies/`

Authorization policy classes for each major model:

- `AdminPolicy`
- `ApiUserPolicy`
- `ApplicationPolicy`
- `LicenseApplicationPolicy`
- `LicensePolicy`
- `PenaltyPolicy`
- `UserPolicy`

Mechanism:

- role-sensitive authorization methods (`viewAny`, `create`, `update`, `delete`, `approve`, `reject`, `manageAdmins`),
- enforced in API controllers and Filament actions.

### `app/Providers/`

- `AppServiceProvider`: currently minimal.
- `Filament/AdminPanelProvider`: defines admin panel identity, middleware stack, discovered resources/pages/widgets, and guard.

Notable architectural note: `bootstrap/providers.php` references `App\Providers\Filament\UserPanelProvider`, but that class is not present in repository files. This is relevant for environment readiness and should be corrected or implemented.

## 5.3 `bootstrap/`

- `app.php`: central app configuration (routing, aliases, guest redirect policy).
- `providers.php`: service provider registration list.
- `cache/`: generated framework cache artifacts.

## 5.4 `config/`

Configuration and security defaults.

Important files for this architecture:

- `auth.php`: defines guards (`web`, `admin`, `web_api`, `api`) and providers (`users`, `admins`, `api_users`).
- `sanctum.php`: Sanctum stateful domains, middleware hooks, guard behavior.
- `services.php`: third-party service keys including `sms` API integration.

Other config files (`app.php`, `cache.php`, `database.php`, etc.) provide framework-level tuning.

## 5.5 `database/`

### `migrations/`

Schema definition for users, admins, applications, license applications, licenses, penalties, notifications, and personal access tokens.

### `factories/`

- test data generation classes (`AdminFactory`, `UserFactory`).

### `seeders/`

- seed pipeline support for initial data.

## 5.6 `public/`

Web root and deployable static artifacts:

- `index.php` front controller,
- built assets and storage exposure,
- static resources and vendor front-end packages.

## 5.7 `resources/`

Presentation-layer source files.

### `resources/views/`

Contains web pages and components:

- Auth pages (`login`, `register`)
- Landing page (`home`)
- Dashboard (`user-dashboard`)
- Livewire views (`apply-form`, `apply-license`, `penalty-panel`, `user-notifications`)
- API token management views (`api-login`, `api-create`, `api-list`)
- Reusable components (`license-apply`, `terms`, home sections, layouts)

### `resources/css` and `resources/js`

Front-end source for Vite pipeline.

## 5.8 `routes/`

- `web.php`: browser routes.
- `api.php`: versioned JSON API.
- `console.php`: artisan command declarations.

## 5.9 `storage/`

Runtime storage:

- uploaded files (`app/`),
- framework caches/sessions,
- application logs.

This project stores user uploads (NIC images, medical reports, license files) on the `public` disk.

## 5.10 `tests/`

Test harness structure:

- base test classes,
- `Browser`, `Feature`, `Unit` directories available.

## 5.11 `vendor/`

Composer-installed dependencies (framework + ecosystem).

---

## 6. Data Model and Persistence Architecture

This prototype’s relational model can be interpreted as follows.

### 6.1 Core actor tables

#### `users`

Stores citizen identity and credentials:

- names,
- NIC (unique),
- email (unique),
- address,
- optional image,
- password,
- remember token,
- timestamps.

#### `admins`

Stores admin panel users:

- name fields,
- unique email,
- password,
- role enum (`superadmin`, `moderator`, `viewer`).

#### `api_users`

Stores API-operator accounts used with guard `web_api` and Sanctum token generation flows:

- first/last names,
- unique `access_id`,
- password,
- timestamps.

### 6.2 Workflow tables

#### `applications`

Represents online new-license requests:

- contact/province/medical details,
- medical document path,
- vehicle group,
- status (`pending`, `approved`, `rejected`),
- `user_id` foreign key with cascade delete.

#### `license_applications`

Represents physical-license add requests:

- license number,
- issue and expiry dates,
- category,
- image path,
- status (`pending`, `approved`, `rejected`),
- `user_id` foreign key.

#### `licenses`

Represents active licenses:

- type,
- number,
- issue/expiry dates,
- category,
- image,
- `user_id` foreign key.

### 6.3 Enforcement and communication tables

#### `penalties`

Tracks violations/fines:

- location,
- amount,
- date issued,
- status (`unpaid`, `paid`, `processing`),
- `user_id` foreign key.

#### `notifications`

Standard Laravel database notifications table with morph relation for any notifiable entity.

#### `personal_access_tokens`

Sanctum token table with token hash, abilities, last-use and expiry columns.

### 6.4 Observed schema-level caveats

From migration analysis:

- `api_users.password` is defined as unique, which is unusual and generally not recommended because multiple users may end up sharing identical hashed output under certain conditions or migration assumptions.
- status constraints attempt to use helper-like methods (`in_array`) and check strings in migrations where strict DB-level enum/check implementation might vary by database driver.

These do not invalidate the prototype but should be reviewed for production hardening.

---

## 7. Authentication and Authorization Architecture

Security identity in this project is multi-guard by design.

### 7.1 Guard architecture (`config/auth.php`)

- `web` → session guard for normal users (`App\Models\User`).
- `admin` → session guard for Filament admins (`App\Models\Admin`).
- `web_api` → session guard for API user token console (`App\Models\ApiUser`).
- `api` → Sanctum guard for API consumers.

This is a strong architectural choice for separating principal types and reducing privilege confusion.

### 7.2 Session authentication mechanism

Controllers and Filament rely on Laravel’s session authentication:

- login attempts verify credentials via configured provider,
- successful login regenerates session,
- logout invalidates session and regenerates CSRF token.

These are baseline anti-session-fixation and session-hygiene controls.

### 7.3 Sanctum token mechanism

Two connected pathways exist:

1. API users log into a web console (`/token/*`) via session guard `web_api`.
2. They create personal access tokens with selected abilities.

Then API consumers call `/api/v1/*` with Sanctum auth enforced by middleware.

### 7.4 Policy authorization mechanism

Policies encode role-aware access decisions and are applied in:

- API controllers through `$this->authorize(...)`,
- Filament action declarations through `->authorize(...)`.

Role logic examples:

- `superadmin` has strongest rights, including admin management and destructive actions.
- `moderator` can often review/update but may not delete in some policies.
- `viewer` has read-only or restricted capability.

### 7.5 Route and middleware guardrails

- protected web routes use `auth`.
- custom anti-resubmission middleware blocks repeated application entries.
- API routes are wrapped in `auth:sanctum`.

### 7.6 CSRF and framework middleware

Forms use `@csrf`, and panel middleware includes CSRF verification.

Combined with session controls, this establishes expected web threat protections for common attack classes.

---

## 8. Security Mechanisms Implemented (and Current Gaps)

This section is explicit because security was requested.

### 8.1 Implemented security mechanisms

1. **Authentication separation by guard**
	- distinct guards for users, admins, and API users reduce cross-domain access confusion.

2. **Session hardening basics**
	- session regeneration on login,
	- session invalidation + token regeneration on logout.

3. **CSRF protection**
	- standard Laravel form CSRF tokens,
	- CSRF middleware in web and Filament flow.

4. **Input validation**
	- controllers and Livewire components validate request fields,
	- file validation (type/size) for image uploads,
	- date ordering checks (`expiry_date` after `issue_date`),
	- uniqueness checks for identifiers.

5. **Authorization policies**
	- role-sensitive CRUD and workflow authorization,
	- explicit approve/reject authority boundaries.

6. **Sanctum tokenization**
	- personal access token creation and revocation,
	- route-level Sanctum middleware on API routes.

7. **Notification logging and state**
	- database notifications provide audit-like user-visible event history.

8. **Rate limiting behavior in admin settings action**
	- Livewire action-level limit to reduce abuse on sensitive update path.

9. **Guard-aware guest redirects**
	- unauthenticated traffic redirected to the correct login endpoint.

### 8.2 Important security caveats observed in current code

The prototype is functional, but there are implementation gaps to address for production-grade security:

1. **Mass assignment risk in API controllers**
	- many controllers call `Model::create($request->all())` and `$model->update($request->all())`.
	- models use `protected $guarded = [];`.
	- this combination allows uncontrolled assignment unless very tightly validated beforehand.

2. **API request validation gaps**
	- API v1 controllers largely lack explicit validation rules before persistence.

3. **Token ability mismatch**
	- token creation UI offers abilities like `read:penalty`, `create:penalty`, `delete:penalty`, while backend currently intersects against `read:user`, `read:payments`, `read:application`.
	- this can create confusion and ineffective authorization semantics.

4. **Password handling inconsistency**
	- `ApiUser` migration marks password as unique,
	- user form in Filament does not obviously hash password in `UserForm` (unlike `AdminForm` and `ApiUserForm` which do hash),
	- this should be normalized and enforced centrally via model casts/mutators or explicit hashing.

5. **TLS verification disabled in SMS channel**
	- `Http::withOptions(['verify' => false])` disables certificate verification and weakens transport security.

6. **Hard-coded SMS recipient in channel**
	- recipient is currently static, not derived from user profile.

7. **Missing provider reference integrity**
	- `UserPanelProvider` referenced but not found, which can break expected boot behavior.

8. **Potential overexposure in policy `viewAny/view` methods**
	- several policies return `true` for broad reads. This may be intentional for prototype speed but should be narrowed for data minimization.

9. **Default admin password in migration**
	- setting a default password in schema is risky operationally.

10. **Terms content vs code enforcement**
	- terms text references advanced safeguards (e.g., biometric workflows and strong encryption posture), but these are not enforced in code paths within this repository.

These caveats are normal for a prototype stage; documenting them is part of responsible architecture analysis.

---

## 9. User-Facing Workflow Mechanisms

### 9.1 Registration and login

User journey:

1. Open register page.
2. Submit personal details + NIC image upload.
3. System validates mandatory fields and duplicate NIC/email.
4. User is created and redirected to login.
5. Login authenticates by NIC + password, then redirects to dashboard.

Mechanically, this combines server-side validation, file storage on `public` disk, and session auth.

### 9.2 Dashboard behavior

`user-dashboard.blade.php` composes the citizen experience:

- top navigation with logout and notification bell,
- conditional rendering based on whether user already has a license,
- action shortcuts for applying online or adding existing license,
- digital license card presentation,
- penalties panel (Livewire) and QR placeholder modal.

The view orchestrates components while data flows from model relationships and Livewire polling.

### 9.3 Online application flow (`ApplyForm`)

Three-step form with progressive validation:

1. Contact and province.
2. Medical and vehicle details + file upload.
3. Review and terms acceptance.

On submit:

- medical image is stored,
- application is persisted with `user_id`,
- user receives database notification.

Route-level middleware (`PreventReSubmission`) blocks duplicate form submissions for same user.

### 9.4 Existing license add flow (`ApplyLicense`)

Two-step process:

1. license details and image,
2. review + terms acceptance.

On submit:

- license application is stored,
- user receives database + SMS notification via custom channel.

Route-level middleware (`CheckLicenseResubmission`) prevents duplicate license application entries.

### 9.5 Notification interaction

`UserNotifications` Livewire component polls and displays unread notifications.

Users can mark each notification as read, updating database state immediately.

This gives event visibility for submission, approval, and license issuance without requiring email.

---

## 10. Admin Panel (Filament) Architecture

The admin panel is a central subsystem in this prototype.

## 10.1 Panel configuration mechanism

`AdminPanelProvider` defines:

- panel id/path (`admin`),
- branding assets,
- login and auth guard (`admin`),
- middleware stack,
- resource/page/widget discovery.

This means most admin behavior is convention-driven through discovered classes.

## 10.2 Resource mechanism

Each resource follows Filament structure:

- Resource class (model binding + pages + schema/table wiring),
- schema/form classes,
- table classes,
- page classes.

### 10.2.1 Applications resource

- displays applicant and submission metadata,
- provides status-based tabs,
- offers `Approve` and `Reject` actions,
- approval triggers `ApplicationApproved` notification.

### 10.2.2 License applications resource

- review queue for physical license additions,
- status iconography and action controls,
- approval action creates a `License` record,
- user is notified via `LicenseAddedNotification`.

This is a key orchestration point where review outcome mutates downstream domain data.

### 10.2.3 Users resource

- manages citizen records,
- supports edits and bulk deletions.

### 10.2.4 Admins resource

- restricted to superadmin navigation visibility,
- actions guarded by `manageAdmins` policy gate.

### 10.2.5 API users resource

- creates and manages API identities,
- includes generated access-id helper,
- password dehydration hashes values at form handling stage.

## 10.3 Admin settings page mechanism

`Settings` page allows profile updates and password change with:

- current password verification,
- new/confirm password checks,
- successful hash update,
- user notifications for errors/success,
- action-level rate limiting.

This is a good pattern for privileged profile controls.

---

## 11. API Architecture (`/api/v1`)

The API is structured as versioned controllers under `App\Http\Controllers\Api\v1`.

### 11.1 Endpoint families

- `/applications`
- `/license-applications`
- `/licenses`
- `/users`
- `/admins`
- `/api-users`
- `/penalties`

Most families expose standard CRUD endpoints and, where relevant, domain actions (`approve`, `reject`).

### 11.2 Security and control in API layer

- route group enforces `auth:sanctum`,
- controller methods invoke `authorize(...)` to apply policy checks,
- responses are JSON; penalties additionally use a JSON resource.

### 11.3 API token console subsystem

Separate from `/api/v1`, there is a web UI under `/token/*`:

- API user signs in,
- creates named tokens with selected capabilities,
- copies one-time plain text token,
- can revoke tokens.

This hybrid mechanism helps non-CLI teams manage machine credentials through browser tooling.

---

## 12. Notifications and External Integration

Notification architecture is event-driven and user-visible.

### 12.1 Database notifications

All primary lifecycle events produce database notifications:

- application submitted,
- application approved,
- license application submitted,
- license added.

Users can consume these in dashboard dropdown.

### 12.2 SMS channel

`App\Notifications\Channels\Sms` sends messages to an external SMS API with bearer token from `config/services.php`.

Mechanism:

- notification class exposes `toSms(...)` message,
- channel transmits request,
- failures logged for investigation.

As noted earlier, this channel currently needs hardening (TLS verification and dynamic recipient resolution).

---

## 13. View and Component Composition Mechanism

`resources/views` reflects a componentized Blade approach:

- pages compose reusable components (`x-home-section-*`, `x-license-apply`, `x-terms`),
- interactive areas are delegated to Livewire components,
- Bladewind provides helper UI primitives (alert/modal/notification behavior).

This enables faster UI iteration for prototype demonstrations while keeping business logic in Livewire/controllers.

The forms are strongly server-centric (Laravel validation and persistence), which improves trust boundaries compared with heavy client-side-only workflows.

---

## 14. Operational, Build, and Test Mechanisms

### 14.1 Setup scripts

Composer defines a `setup` script that performs:

- dependency install,
- `.env` bootstrap,
- key generation,
- migrations,
- npm install and production build.

### 14.2 Development script

`composer dev` runs multiple services concurrently:

- app server,
- queue listener,
- Vite dev server.

### 14.3 Testing

`composer test` clears config and runs test suite.

Current repository includes test scaffolding. Expanding behavioral tests around approvals, policies, and token capabilities would strengthen architecture confidence.

---

## 15. Architectural Strengths of This Prototype

From analysis, this repository already demonstrates strong prototype-level architecture decisions:

1. **Clear separation of citizen, admin, and API-user identities**
2. **Role-based policy system integrated into UI and API**
3. **Event-oriented notifications tied to workflow transitions**
4. **Versioned API design from early stage**
5. **Reactive UX through Livewire while preserving server-side trust model**
6. **Filament resource composition for rapid operational tooling**
7. **Business process guardrails via custom middleware**

These are meaningful and non-trivial foundations for a licensing platform prototype.

---

## 16. Prototype Constraints and Refactoring Priorities

Because this is explicitly a prototype, the right next step is controlled hardening rather than broad rewrites. Recommended priority order:

### Priority 1 (security-critical)

1. Replace `$request->all()` writes with validated DTO-like arrays.
2. Restrict model mass assignment (`$fillable`) per model.
3. Add explicit API request validation for all create/update endpoints.
4. Remove `verify => false` from SMS HTTP client options.
5. Normalize password hashing path for all user classes.

### Priority 2 (authorization consistency)

1. Align token abilities in UI and backend whitelist.
2. Optionally enforce ability checks at endpoint level (`tokenCan`).
3. Review overly permissive read policy methods.

### Priority 3 (reliability and maintainability)

1. Resolve missing `UserPanelProvider` registration mismatch.
2. Improve migration-level constraints and portability.
3. Add comprehensive tests for policies and approval transitions.
4. Add logging/auditing around admin approval/rejection actions.

### Priority 4 (product maturity)

1. Introduce payment integration for penalties.
2. Add true QR verification payloads/signatures.
3. Expand document verification and anti-fraud checks.
4. Add admin analytics dashboard (submission volume, approval SLA, violation trends).

---

## 17. End-to-End Flow Examples

### 17.1 New applicant flow

1. User registers with NIC and image.
2. Logs in and opens dashboard.
3. Chooses “Apply Online”.
4. Completes 3-step Livewire form.
5. Receives submission notification.
6. Admin reviews in Filament and approves/rejects.
7. User sees notification update and eventual license state changes.

### 17.2 Existing card holder flow

1. User logs in and chooses “Add Physical Card”.
2. Submits 2-step license application with image.
3. Admin approves in Filament.
4. System creates actual `License` record.
5. User receives notification and license appears on dashboard.

### 17.3 API operator flow

1. API user logs into `/token/login`.
2. Creates token with chosen capabilities.
3. Copies plaintext token from one-time display.
4. Calls `/api/v1/*` endpoints using bearer token.
5. Revokes token when no longer needed.

---

## 18. Productionization Checklist (Practical)

Before deploying as a real public system, complete at minimum:

- [ ] enforce strict validation in all API writes
- [ ] remove mass-assignment risks
- [ ] harden password and secret handling
- [ ] enforce token abilities at endpoint/policy level
- [ ] secure SMS channel TLS and dynamic recipients
- [ ] add audit logs for approvals/rejections/admin actions
- [ ] verify file upload scanning and content-type handling
- [ ] introduce robust error handling and user-safe fallback messages
- [ ] add integration tests for each critical workflow
- [ ] resolve provider boot mismatches

---

## 19. Quick Start (Current Prototype)

1. Install dependencies:

```bash
composer install
npm install
```

2. Prepare environment:

```bash
cp .env.example .env
php artisan key:generate
php artisan migrate
```

3. Link storage and run:

```bash
php artisan storage:link
composer dev
```

4. Access:

- Web app: `/`
- Admin panel: `/admin`
- API token console: `/token/login`
- API endpoints: `/api/v1/*` (Sanctum protected)

---

## 20. Final Summary

This codebase is a well-scoped **prototype of a digital licensing system** with meaningful architecture already in place:

- multi-role authentication,
- policy-based authorization,
- citizen workflows for both new and existing license pathways,
- admin moderation via Filament,
- API access management via Sanctum,
- event notifications via database (and SMS integration path).

It successfully demonstrates how drivers can apply for new licenses, add existing licenses, and track related state in a unified portal while administrators retain review authority.

The next stage should focus on security hardening, validation rigor, and consistency between token capabilities, policies, and persistence boundaries. With those improvements, the project can evolve from prototype into a production-ready architecture baseline.

---

## 21. Detailed Endpoint and Responsibility Matrix

This section maps each endpoint family to its technical responsibility, data interactions, and security controls.

### 21.1 Web endpoints (`routes/web.php`)

#### Authentication

- `GET /login` → renders user login page.
- `POST /login` → validates NIC/password and starts authenticated session.
- `POST /logout` → ends session and regenerates CSRF token.
- `GET /register` → renders registration page.
- `POST /register` → validates and persists user plus optional NIC image.

Security controls in this lane:

- request validation,
- session regeneration,
- uniqueness checks,
- CSRF tokens.

#### Citizen pages

- `GET /` → public landing page.
- `GET /userdashboard` → authenticated dashboard with conditional UX by license state.
- `GET /apply` → new application flow via Livewire + anti-resubmission middleware.
- `GET /add` → existing license flow via Livewire + anti-resubmission middleware.

Security controls in this lane:

- route auth middleware,
- submission guard middleware,
- Livewire step validation,
- model association through authenticated identity.

#### API token management pages

- `GET /token/login` → API user login page.
- `GET /token` → token list (requires `auth:web_api`).
- `GET /token/create` → token creation form.
- `POST /token/store` → creates Sanctum personal access token.
- `DELETE /token/revoke/{id}` → revokes token owned by API user.
- `POST /token/logout` → logs out API user web session.

Security controls in this lane:

- separate guard (`web_api`),
- token ownership checks on revoke,
- ability subset filtering before token issuance.

### 21.2 API endpoints (`routes/api.php`)

All API v1 endpoints are grouped under:

- URL prefix: `/api/v1`
- Middleware: `auth:sanctum`

#### Applications

- `GET /applications`
- `POST /applications`
- `GET /applications/{id}`
- `PUT /applications/{id}`
- `DELETE /applications/{id}`
- `POST /applications/{id}/approve`
- `POST /applications/{id}/reject`

#### License Applications

- `GET /license-applications`
- `POST /license-applications`
- `GET /license-applications/{id}`
- `PUT /license-applications/{id}`
- `DELETE /license-applications/{id}`
- `POST /license-applications/{id}/approve`
- `POST /license-applications/{id}/reject`

#### Licenses

- `GET /licenses`
- `POST /licenses`
- `GET /licenses/{id}`
- `PUT /licenses/{id}`
- `DELETE /licenses/{id}`
- `POST /licenses/{id}/approve`
- `POST /licenses/{id}/reject`

#### Users / Admins / API users / Penalties

- standard API resource CRUD patterns.
- penalties use `PenaltyResource` transformation on some responses.

Security controls in this lane:

- Sanctum authentication,
- policy-based authorization checks,
- per-resource ownership/role logic as expressed by policy methods.

### 21.3 Responsibility split by layer

This split is useful when assigning engineering tasks:

- **Views + Livewire**: collect and present user data, provide UX feedback.
- **Controllers**: orchestrate HTTP request lifecycle.
- **Models**: persistence and relations.
- **Policies**: authorization truth table.
- **Middleware**: process-level route guardrails.
- **Notifications**: asynchronous user communication side effects.
- **Config/Providers**: runtime behavior and panel composition.

This mapping can be used to avoid “fat controllers” and preserve long-term maintainability.

---

## 22. Architectural Decision Notes (Why This Shape Works for a Prototype)

### 22.1 Why Livewire is a good fit here

The primary citizen workflows are multi-step forms with server-trusted validation and file handling. Livewire allows:

- stateful wizard UX without a separate SPA,
- direct use of Laravel validation,
- reduced API contract overhead at early stage,
- easier prototyping for small teams.

For this project’s current scope, this is efficient and keeps complexity lower than introducing a dedicated frontend SPA framework.

### 22.2 Why Filament accelerates operational workflow

Licensing systems require heavy back-office operations. Filament provides:

- fast CRUD with table actions,
- role-aware action authorization,
- tabbed review queues,
- low-code admin page assembly.

This makes the prototype viable quickly, especially for demonstrating approve/reject mechanics and records administration.

### 22.3 Why separate principal types are important

Using distinct models/guards (`User`, `Admin`, `ApiUser`) prevents role overlap and accidental privilege inheritance. This is architecturally cleaner than storing all actor types in one table during early prototyping.

### 22.4 Why policy-first authorization is scalable

Policies centralize permission logic and make it reusable across:

- API controllers,
- Filament UI actions,
- potentially future command/job/event handlers.

As business rules grow (regional restrictions, office assignment, SLA ownership), extending policy logic is straightforward.

### 22.5 Why versioned API is future-proof

Even in prototype stage, `/api/v1` prevents future breaking changes from disrupting integrators. A future `/api/v2` can be introduced without deleting legacy contracts.

---

## 23. Threat Model Snapshot (Prototype-Oriented)

This is a practical threat-model summary suitable for planning hardening work.

### 23.1 Assets

High-value assets include:

- personally identifiable information (name, NIC, address, email),
- uploaded identity and medical documents,
- license records,
- penalty records,
- API credentials and access tokens,
- admin privilege surfaces.

### 23.2 Trust boundaries

The architecture has clear boundaries:

1. Public browser traffic boundary (unauthenticated).
2. Authenticated citizen session boundary (`web`).
3. Authenticated admin panel boundary (`admin`).
4. API token management boundary (`web_api`).
5. API bearer-token boundary (`auth:sanctum`).
6. External SMS provider boundary.

Each boundary should be assessed for authn, authz, input validation, and transport security.

### 23.3 Potential attack paths

1. **Mass assignment abuse** if attacker controls hidden fields in API requests.
2. **Privilege escalation** if policy logic or guard binding is misconfigured.
3. **Token misuse** if capability semantics are inconsistent.
4. **Sensitive data exposure** through permissive read endpoints.
5. **Upload abuse** if files are accepted but not scanned or transformed safely.
6. **Transport interception risk** in SMS path due to disabled TLS verification.
7. **Credential hygiene issues** via default or weak admin secret lifecycle.

### 23.4 Security hardening strategy by horizon

#### Immediate

- strict request validators,
- narrow writable fields,
- remove insecure HTTP options,
- align token capability model.

#### Short term

- endpoint-level ability checks,
- centralized audit logging,
- hardened password lifecycle and rotation.

#### Mid term

- file scanning pipeline,
- signed QR payload architecture,
- stronger anti-fraud and anomaly detection patterns.

This roadmap keeps momentum while reducing high-impact risks quickly.

---

## 24. Suggested Clean Architecture Evolution Path

If this prototype is expanded into a long-lived product, a staged architecture evolution will prevent uncontrolled complexity.

### Stage 1: service extraction without overengineering

Extract core use-cases from controllers/Livewire into application services, for example:

- `SubmitApplicationService`
- `SubmitLicenseApplicationService`
- `ApproveApplicationService`
- `ApproveLicenseApplicationService`
- `IssueLicenseFromApplicationService`

Benefits:

- business logic centralized,
- easier to test,
- reusability for web/API/admin triggers.

### Stage 2: formal request/response contracts

Introduce request classes and DTO-style mapping for all API writes and important web writes.

Benefits:

- consistent validation and shape guarantees,
- reduced accidental field writes,
- easier API documentation generation.

### Stage 3: domain events and listeners

Replace direct side-effects in table actions/components with events, such as:

- `ApplicationApprovedEvent`
- `LicenseApplicationApprovedEvent`

Listeners can then send notifications, write audit logs, and fan out integrations cleanly.

### Stage 4: policy + ability convergence

Unify policy outcomes and token scopes into one capability map. This avoids duplicated permission semantics between session actors and API actors.

### Stage 5: observability and compliance

Add structured logs, action trails, retention policies, and access reports.

For public-sector licensing, this is often as important as feature correctness.

---

## 25. Team Onboarding Notes

For new developers joining this repository, the fastest understanding path is:

1. Read `routes/web.php` and `routes/api.php` for entry points.
2. Inspect `ApplyForm` and `ApplyLicense` for citizen workflow logic.
3. Inspect `ApplicationResource` + `LicenseApplicationResource` tables for approval logic.
4. Inspect `auth.php` and `Policies/*` to understand role matrix.
5. Inspect migrations to understand persistence model.
6. Inspect notification classes and dashboard notification component.

Practical guideline:

- if change is about user workflow UX, start from Livewire + Blade,
- if change is about approval/business decisions, start from Filament resources + policies,
- if change is about integrations, start from API controllers + services config + notification channels.

This onboarding order significantly reduces cognitive load.

---

## 26. Conclusion for Stakeholders

From an architecture perspective, this repository successfully demonstrates a realistic digital licensing journey end-to-end:

- user onboarding,
- license submission pathways,
- administrative moderation,
- notification feedback loop,
- API ecosystem entrypoint.

It is already suitable for:

- internal demos,
- architecture reviews,
- workflow validation with domain stakeholders,
- rapid iteration before strict production controls are finalized.

With focused hardening in validation, assignment control, capability alignment, and transport security, the project can transition smoothly from prototype to a dependable production baseline for digital licensing operations.
