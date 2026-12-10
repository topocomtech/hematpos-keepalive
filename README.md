# HematPOS keep-alive

A scheduled GitHub Action that pings the HematPOS Render health endpoint every 5 minutes so the free Render web service does not spin down after ~15 minutes of inactivity.

- Endpoint: `https://hematpos-pork-preview.onrender.com/api/health`
- Schedule: every 5 minutes
- Manual run: **Actions → Keep HematPOS Render awake → Run workflow**
- The workflow makes one small heartbeat commit per day so GitHub does not disable the schedule for repository inactivity.
- No application code, credentials, or client data is stored in this repository.

## Important limitations

- GitHub Actions schedules are **best effort** and can be delayed. If a run is delayed by more than Render's idle window, the service can still sleep.
- **This does not make the free Render database persistent.** Render free instances use ephemeral storage; the database is recreated on restart/redeploy. For real client data, use a Render paid plan with a persistent disk, or a VPS.
