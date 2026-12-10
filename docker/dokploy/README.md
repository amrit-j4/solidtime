# Deploying on Dokploy

1. Dokploy -> Project -> Create Service -> **Compose** (type: Docker Compose).
2. Provider: GitHub, repo `amrit-j4/solidtime`, branch `main`, compose path `./docker-compose.dokploy.yml`.
3. **Environment** tab:
   ```
   APP_URL=https://clock.applyworldgroup.com.au
   APP_KEY=base64:<openssl rand -base64 32>
   DB_PASSWORD=<openssl rand -hex 24>
   SUPER_ADMINS=you@example.com
   APP_ENABLE_REGISTRATION=on        # set to invite-only (or off) once your account exists
   # Optional SMTP (default MAIL_MAILER=log just writes mails to the log):
   # MAIL_MAILER=smtp
   # MAIL_HOST=...  MAIL_PORT=587  MAIL_USERNAME=...  MAIL_PASSWORD=...  MAIL_ENCRYPTION=tls
   # MAIL_FROM_ADDRESS=no-reply@applyworldgroup.com.au
   ```
4. **Domains** tab: host `clock.applyworldgroup.com.au`, service `app`, port `8000`, HTTPS on (Let's Encrypt).
   The DNS A record must point at the Dokploy server first.
5. Deploy. Migrations run automatically on start (`AUTO_DB_MIGRATE=true`); Passport keys are generated once into the storage volume.

Create a user from the CLI instead of registering (app container terminal):
`php artisan admin:user:create "Your Name" "you@example.com" --ask-for-password`

Data lives in the `app_storage` and `database_data` volumes. Back up the Postgres volume.
