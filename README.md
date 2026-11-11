# DocuSign — Django Contract Signing Prototype

A Django web application that lets authenticated users create and manage contract-signing requests and initiate embedded electronic-signature flows through the Dropbox Sign (formerly HelloSign) API.

> **Project status:** The current implementation is an integration prototype. The signing view creates requests in test mode, and the repository includes API diagnostic endpoints. Review the security and production-readiness notes before exposing it to real users or documents.

## Features

- User registration, login, and logout using Django authentication.
- Create a contract record with recipient name and email address.
- List and view contracts belonging to the signed-in creator.
- Start an embedded Dropbox Sign signature request and redirect to its signing URL.
- Store the external signature-request ID and signing URL on the contract record.
- Delete contract records.
- A success page and API diagnostic views for integration development.

## Technology

- Python
- Django 5.2.5
- SQLite (default development database)
- Dropbox Sign Python SDK (`dropbox-sign`)
- DocuSign eSign Python SDK (`docusign-esign`) is also listed in the dependency file
- `python-dotenv` for environment-based integration settings
- Requests and PyJWT

## Requirements

- Python 3.10+ (use a version supported by the pinned dependencies).
- Dropbox Sign API credentials for the integration.
- Network access for package installation and API requests.

## Quick start

### 1. Clone the repository

```bash
git clone https://github.com/SadeghSharbaf/DocuSign.git
cd DocuSign
```

### 2. Create and activate a virtual environment

Windows PowerShell:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

macOS / Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Configure environment variables

Create a local `.env` file in the project root:

```env
DROPBOX_SIGN_API_KEY=your_api_key
DROPBOX_SIGN_CLIENT_ID=your_client_id
DROPBOX_SIGN_RETURN_URL=http://127.0.0.1:8000/contract/success/
```

The settings module reads these values for the Dropbox Sign integration. Never commit the real `.env` file or API credentials.

### 5. Initialize the database

```bash
python manage.py migrate
python manage.py createsuperuser
```

### 6. Run the application

```bash
python manage.py runserver
```

Open http://127.0.0.1:8000/.

## Main routes

| Route | Purpose |
| --- | --- |
| `/register/` | Create an account |
| `/login/` | Sign in |
| `/logout/` | Sign out |
| `/contract/new/` | Create a contract request |
| `/contract/list/` | List the current user's contracts |
| `/contract/detail/<id>/` | View a contract |
| `/contract/sign/<id>/` | Start or revisit the signing flow |
| `/contract/delete/<id>/` | Delete a contract |

## Integration notes

The current signing flow calls the Dropbox Sign service helper and stores the returned request ID and signing URL. The view currently passes `test_mode=True`, so treat the flow as a test integration rather than a production signing workflow.

The project settings expect the following environment values:

- `DROPBOX_SIGN_API_KEY`
- `DROPBOX_SIGN_CLIENT_ID`
- `DROPBOX_SIGN_RETURN_URL` (optional; a local development URL is used by default)

## Security and production readiness

The current checked-in settings contain a development secret key and set `DEBUG = True`. Before any deployment:

- Replace the in-source secret key with a strong environment-provided secret and rotate it if it has ever been exposed.
- Set `DEBUG = False` and configure `ALLOWED_HOSTS`.
- Protect or remove diagnostic endpoints such as the account and embedded-request test views; do not expose API response headers or raw service responses publicly.
- Enforce authorization and ownership checks on every contract action, including deletion.
- Validate recipient data and handle API failures without returning sensitive provider details to visitors.
- Use HTTPS and secure session/cookie settings.
- Store real contracts and signature artifacts securely, with appropriate retention and access controls.
- Review Dropbox Sign application permissions, callback handling, and production-mode requirements before enabling real signatures.

## License

No license is currently specified in this repository.
