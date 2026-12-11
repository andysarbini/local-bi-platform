# Troubleshooting: PostgreSQL Password Mismatch in Superset

## Summary

When connecting Apache Superset to the Northwind PostgreSQL database, the database connection could be created, but SQL Lab queries and schema discovery failed with:

```text
The password provided for username "superset" is incorrect.
```

The Docker network path and PostgreSQL authentication were independently tested from both the Superset application container and the Superset worker container. Both tests succeeded when the correct password was supplied interactively. The issue was therefore isolated to the credentials saved in the Superset database connection, rather than basic Docker network connectivity.

## Environment

| Setting | Value |
|---|---|
| PostgreSQL container | `bi-postgres` |
| Superset container | `bi-superset` |
| Superset worker container | `bi-superset-worker` |
| Docker network hostname | `db` |
| PostgreSQL port | `5432` |
| Database | `northwind` |
| PostgreSQL role | `superset` |
| Superset connection display name | `Northwind 2` |

> Do not store database passwords, tokens, or other secrets in this repository. The values above describe connection settings only.

## Symptoms

- The database connection could be added in Superset.
- SQL Lab and schema discovery returned a PostgreSQL authentication error stating that the password for user `superset` was incorrect.
- The password contained special characters, so incorrect handling or stale saved credentials were considered possible causes.
- Editing the connection showed a masked password. This is expected behavior: Superset does not reveal the saved password in the edit form.

## Diagnosis

### 1. Confirm that the containers are running

From PowerShell:

```powershell
docker ps
```

Confirm that `bi-postgres`, `bi-superset`, and `bi-superset-worker` are running and healthy where health checks are configured.

### 2. Test Docker network connectivity

```powershell
docker exec -it bi-superset python -c "import socket; s=socket.create_connection(('db',5432),5); print('PostgreSQL network connection: SUCCESS'); s.close()"
```

A successful result confirms that the Superset container can reach PostgreSQL over the Docker network. It does not, by itself, verify the password.

### 3. Test PostgreSQL authentication from the Superset container

Run this command and enter the password at the prompt (do not put the password directly in the command):

```powershell
docker exec -it bi-superset python -c "import getpass, psycopg2; p=getpass.getpass('PostgreSQL password: '); c=psycopg2.connect(host='db', port=5432, dbname='northwind', user='superset', password=p); print('PostgreSQL authentication: SUCCESS'); c.close()"
```

The same test can be run from the worker container by replacing `bi-superset` with `bi-superset-worker`.

In this case, authentication succeeded from both containers when the correct password was entered interactively. This showed that PostgreSQL accepted the role and password, while the Superset connection's saved credential still needed correction.

### 4. Use the configured PostgreSQL role

The container did not have a PostgreSQL role named `postgres`; attempting to connect as that role returned:

```text
FATAL: role "postgres" does not exist
```

Use the existing `superset` role instead:

```powershell
docker exec -it bi-postgres psql -U superset -d northwind
```

## Resolution that worked

1. Connect to the database using the existing `superset` role:

   ```powershell
   docker exec -it bi-postgres psql -U superset -d northwind
   ```

2. At the PostgreSQL prompt, change the role password using PostgreSQL's interactive password command:

   ```sql
   \\password superset
   ```

   Enter the new password twice when prompted. This avoids putting the password in shell history or SQL command text.

3. In Superset, open **Settings → Database Connections**, edit the Northwind connection, and enter the same new password. Keep the connection settings:

   - Host: `db`
   - Port: `5432`
   - Database name: `northwind`
   - Username: `superset`
   - Password: the newly set password

4. Save the connection and test it in SQL Lab.

The password was changed to a temporary alphanumeric value during this troubleshooting session, then re-entered in the Superset connection. Do not reuse a temporary troubleshooting password for a production deployment; use a strong secret and store it securely.

## Verification

After updating the saved credential, this query ran successfully in Superset SQL Lab:

```sql
SELECT COUNT(*) AS total_sales
FROM mart.fact_sales;
```

Expected and observed result:

| total_sales |
|---:|
| 2155 |

The `mart` schema also appeared in Superset's schema selector. This confirmed that Superset could authenticate and query the Northwind data mart.

## Important distinction: masked passwords and special characters

- A masked password in Superset's edit form is normal. The application intentionally does not display the stored secret in plain text.
- A password containing special characters may need URL encoding if it is manually embedded in a SQLAlchemy connection URI. Do not URL-encode a password entered into the dedicated Password field of the form unless the form's documentation specifically requires it.
- In this incident, special characters were a reasonable diagnostic suspicion, but the verified fix was resetting the PostgreSQL role password interactively and entering the matching value in the Superset connection. The investigation did not prove that URL encoding itself was the root cause.
- Never commit a real password to `.env.example`, README files, screenshots, SQL scripts, or Git history.

## Separate SQL Lab restriction encountered during diagnosis

A test query using `current_database()` and `current_user()` was rejected with a Superset DB engine error listing disallowed SQL functions. This was a separate SQL Lab security restriction, not evidence of a PostgreSQL password problem.

Use a simple query to test execution instead:

```sql
SELECT 1 AS connection_test;
```

Then test access to the data mart:

```sql
SELECT COUNT(*) AS total_sales
FROM mart.fact_sales;
```

## Lessons learned

1. Separate Docker network connectivity tests from database authentication tests.
2. Test credentials from the same containers that run Superset and its workers.
3. Use the PostgreSQL role that actually exists; do not assume the role is named `postgres`.
4. Update the saved Superset connection after changing a PostgreSQL role password.
5. Treat masked passwords as expected UI behavior.
6. Never expose credentials in commands, screenshots, logs, or GitHub commits.
