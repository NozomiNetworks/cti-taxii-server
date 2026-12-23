
Reset Password API
==================

``POST /users/reset_password/``

Allows the authenticated user to set a new password for **their own account
only**.  The target user is always the caller; there is no way to change
another user's password through this endpoint.

Authentication
--------------

HTTP Basic auth with the user's current credentials::

    Authorization: Basic base64(<username>:<password>)

Request
-------

The request must include the following headers:

- ``Accept: application/taxii+json;version=2.1``
- ``Content-Type: application/json``

The request body must contain a ``password`` field with the new password in
plaintext.  The server hashes the password (PBKDF2) before storing it.

Example::

    curl -u "user1:current-password" \
         -H "Accept: application/taxii+json;version=2.1" \
         -H "Content-Type: application/json" \
         -d '{"password": "NewSecurePassword123"}' \
         -X POST https://<server>/users/reset_password/

Response
--------

On success the endpoint returns ``200 OK`` with the updated user object
(the password is never included in the response):

.. code-block:: json

    {
        "_id": "user1",
        "company_name": "Example Corp",
        "contact_name": "Jane Doe",
        "created": "2026-11-02T10:14:57.319862Z",
        "updated": "2026-12-23T09:41:02.112233Z",
        "is_admin": false,
        "license": "nozomi"
    }

Errors
------

===================  =========================================================
Status               Condition
===================  =========================================================
``400``              ``password`` field missing from the request body
``401``              Missing or invalid credentials
``406``              Invalid or missing ``Accept`` header media type
``501``              No authentication backend configured (this endpoint
                     requires the MongoDB authentication backend)
===================  =========================================================

Notes
-----

- The current password is not re-verified in the request body: Basic auth
  already proves the caller's identity.
- Available to **all authenticated users**, not just admins.
- New credentials take effect immediately on the next request.
- Passwords are never logged; usernames are anonymized in logs (ADR-001).
