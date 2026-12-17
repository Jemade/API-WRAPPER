# Generation and webhook failure handling

Generation audits record the upstream provider outcome independently of optional
webhook notifications. A webhook dispatch or persistence error is logged and its
transaction is rolled back; it does not replace a successful generation response
or mask the original provider exception. Webhook delivery remains synchronous and
uses the existing retry policy.

Editable installation includes only the `app` package; migration scripts remain
available in the repository for Alembic commands.
