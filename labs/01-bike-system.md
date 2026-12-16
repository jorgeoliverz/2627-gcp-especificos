 # Lab 1 – Ciclova's bike system on Cloud SQL

⏱ 5 min (part A) + 30 min (part B)

> 🚲 **Brief.** Ciclova runs public bikes on the 275 real stations of Valencia. Every rental and every return changes the operational database. Your job today: get that database running in the cloud, put real traffic on it, and (in Lab 2) stream every change into BigQuery so that the rebalancing vans know where to go.

✅ **Done when:** Cloud SQL has 275 stations, bikes are being rented and returned by the `ride-simulator` job, and you can name the 5 emptiest stations.

**How to read the steps**

| Mark             | Meaning                                                                                                        |
| ------------------ | ---------------------------------------------------------------------------------------------------------------- |
| ▶ **Guided**    | New for you: the full command is given. Read it before you run it.                                             |
| ✏️ **Fill in** | You've done this before (SQL session, Cloud Run session): complete the `___`. We go through the solution together after the lab. |
| 🧭 **Free**      | Only the goal and a hint. We go through the solution together after the lab.                                                        |
| 🔮 **Predict**   | Write your guess down **before** you run anything. Then check.                                                 |
| 🤔 **Discuss**   | With your neighbour, 1–2 minutes. We'll compare in the solution walkthrough.                                  |

---

## Part A: start the database (5 min)

### 1.1 ▶ Set up

```bash
git clone https://github.com/frkroe/2627-gcp-especificos.git      # first time only
cd 2627-gcp-especificos
cp config.env.example config.env      # fill in ALIAS, PROJECT_ID and PROJECT_NUMBER (same as in Cloud Intro)
source config.env
gcloud config set project "$PROJECT_ID"
echo $SA_DEFAULT      # <number>-compute@developer.gserviceaccount.com; if it starts with "-compute", fill in PROJECT_NUMBER

gcloud services enable sqladmin.googleapis.com sql-component.googleapis.com run.googleapis.com \
  cloudbuild.googleapis.com artifactregistry.googleapis.com compute.googleapis.com \
  datastream.googleapis.com bigquery.googleapis.com
```

Three database passwords, generated and appended to your `config.env` (so `source config.env` brings them back in any new terminal):

```bash
echo "export PG_ROOT_PASSWORD=$(openssl rand -hex 12)" >> config.env   # user postgres (you, in Cloud SQL Studio)
echo "export APP_PASSWORD=$(openssl rand -hex 12)" >> config.env       # user ciclova_app (the simulator)
echo "export DS_PASSWORD=$(openssl rand -hex 12)" >> config.env        # user datastream (Lab 2)
source config.env
```

> 🔒 `config.env` is in `.gitignore`. In production, passwords live in **Secret Manager**; our Editor role can create secrets but nobody in the project can read them, so today we keep them in this local file.

### 1.2 ✏️ Create the instance (it takes ~10 minutes, so start it now)

Remember the SQL session: Postgres 16 on the **smallest, cheapest** machine.

```bash
gcloud sql instances create "$SQL_INSTANCE" \
  --database-version=POSTGRES_16 \
  --edition=___ \
  --tier=___ \
  --region="$REGION" \
  --storage-size=10GB \
  --database-flags=cloudsql.logical_decoding=on \
  --root-password="$PG_ROOT_PASSWORD" \
  --async
```

| Flag                           | Hint                                                                                                                        |
| -------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `--edition`                    | Postgres 16 defaults to *Enterprise Plus*, which has no shared-core machines. Which edition does?                           |
| `--tier`                       | The shared-core machine with the smallest name. Not covered by the SLA: fine for a lab, never for production.               |
| `cloudsql.logical_decoding=on` | **New:** Postgres writes enough detail in its write-ahead log (WAL) for other systems to read every change. Lab 2 needs it. |

⏸ **Stop here.** Back to the slides (how CDC works) while the instance is being created.

---

## Part B: the bike system (30 min)

```bash
cd 2627-gcp-especificos && source config.env      # in every new terminal
gcloud sql instances describe "$SQL_INSTANCE" --format="value(state)"    # wait for RUNNABLE
```

### 1.3 ✏️ Database and application user

Create the database `$DB_NAME` and the user `ciclova_app` (password `$APP_PASSWORD`) on your instance.

```bash
gcloud sql databases create ___ --instance="$SQL_INSTANCE"
gcloud sql users create ___ --instance="$SQL_INSTANCE" --password=___
```

### 1.4 ✏️ Deploy the ride simulator (it builds for ~3 minutes: start it, then do 1.5)

The simulator is a **Cloud Run job** (`simulator/main.py`): it rents and returns bikes for a few minutes, then stops. It connects to Cloud SQL through the built-in **Cloud SQL connector**: a Unix socket under `/cloudsql/<connection name>`, no IP address, no open port.

```bash
# the repository where `--source` deploys store their images (Cloud Intro's cleanup deleted it)
gcloud artifacts repositories describe cloud-run-source-deploy --location="$REGION" >/dev/null 2>&1 ||
  gcloud artifacts repositories create cloud-run-source-deploy --repository-format=docker \
    --location="$REGION" --labels="$LABELS"

gcloud run jobs deploy ride-simulator \
  --source=___ \
  --region="$REGION" \
  --service-account="$SA_DEFAULT" \
  --set-cloudsql-instances=___ \
  --set-env-vars="HOST_IP=/cloudsql/___,DB_NAME=$DB_NAME,DB_USER=ciclova_app,DB_PASSWORD=$APP_PASSWORD,MODE=ride,MINUTES=10,RIDES_PER_MIN=60" \
  --task-timeout=30m \
  --max-retries=0 \
  --labels="${LABELS},app=ride-simulator"
```

Hints: the folder with the `Dockerfile`; the instance's **connection name** is already in your `config.env`.

`DB_PASSWORD` as a plain environment variable is visible to anyone who can read the job's configuration. Production uses `--set-secrets` (Secret Manager) instead.

### 1.5 ▶ Create the tables (Cloud SQL Studio, while the job builds)

Console: **SQL → ciclova-db → Cloud SQL Studio**. Log in with database `bikeshare`, user `postgres` and your root password (`echo $PG_ROOT_PASSWORD`).

Copy each file into the Studio editor and press **Run**, one after the other (open it in your editor, or `cat sql/01_schema.sql`):

1. `sql/01_schema.sql`: `stations`, `bikes`, `riders`, `trips`. Read the comments: which columns will change with every rental?
2. `sql/02_app_user.sql`: lets `ciclova_app` read and write them, and nothing else.

### 1.6 ▶ Load the city

The same job, in **seed** mode: it loads the 275 stations, ~2,200 bikes and 400 (fake) riders.

```bash
gcloud run jobs execute ride-simulator --region="$REGION" --wait --update-env-vars=MODE=seed
```

🔮 **Predict:** what happens if you run exactly the same command a second time? Write it down, then run it and read the job's log (**Cloud Run → Jobs → ride-simulator → Executions → Logs**).

### 1.7 ▶ Good morning, Valencia

Start a 10-minute morning rush (the default mode is `ride`, scenario `morning`):

```bash
gcloud run jobs execute ride-simulator --region="$REGION" --async
```

Watch its log for a minute: one line per minute with rentals, returns and empty/full stations.

🔮 **Predict:** in the morning, people ride from the residential neighbourhoods into the centre. Ten minutes from now, where will the **full** stations be, and where the **empty** ones?

### 1.8 🧭 Where should the vans go?

In Cloud SQL Studio, write a query that lists the **5 emptiest** stations (fewest bikes available, relative to their capacity), with their name and bike count. Then the **5 fullest**.

Hint: `stations` has `bikes_available`, `docks_available` and `capacity`.

Run it again in 2 minutes: the list changes while you watch. Was your prediction right?

🤔 **Discuss:** why is the simulator a Cloud Run **job** and not a **service**? And why shouldn't the operations team's dashboard run this query against Cloud SQL every 10 seconds?

✅ **Checkpoint:** `SELECT COUNT(*) FROM stations;` returns 275, `SELECT COUNT(*) FROM trips;` keeps growing, and you have your two lists.

## Troubleshooting

| Symptom                                                                                                                                                                                                                                                                                 | Fix                                                                                                                                                                                                                                                      |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Invalid Tier (db-f1-micro) for (ENTERPRISE_PLUS) Edition`                                                                                                                                                                                                                              | This edition has no shared-core machines: read the hint for `--edition` in 1.2 again.                                                                                                                |
| `argument --tier: ... ___` or similar                                                                                                                                                                                                                                                   | You ran the command with a `___` still in it: fill it in.                                                                                                                                                                                                |
| `echo $PG_ROOT_PASSWORD` is empty | Run `source config.env` again. If the lines aren't at the end of `config.env`, repeat 1.1. If the instance already exists, set a new root password: `gcloud sql users set-password postgres --instance=$SQL_INSTANCE --password=$PG_ROOT_PASSWORD`. |                                                                                                                                                                                                                                                          |
| `The artifact repository provided does not exist`                                                                                                                                                                                                                                       | Run the `gcloud artifacts repositories create ...` command in 1.4, then deploy again.                                                                                                                                                                    |
| Job fails: `password authentication failed for user "ciclova_app"`                                                                                                                                                                                                                      | `gcloud sql users set-password ciclova_app --instance=$SQL_INSTANCE --password=$APP_PASSWORD`, then execute again.                                                                                                                                       |
| Job fails: `permission denied for table ...`                                                                                                                                                                                                                                            | Run `sql/02_app_user.sql` again as `postgres`.                                                                                                                                                                                                           |
| Job fails: `relation "stations" does not exist`                                                                                                                                                                                                                                         | Run `sql/01_schema.sql` (1.5) in database `bikeshare`, not `postgres`.                                                                                                                                                                                   |
| Job log: `No stations found: run the job with MODE=seed first`                                                                                                                                                                                                                          | Do 1.6.                                                                                                                                                                                                                                                  |
| Job fails: `could not connect ... /cloudsql/...`                                                                                                                                                                                                                                        | `--set-cloudsql-instances` and `HOST_IP` must both use the instance's connection name. Check with `gcloud run jobs describe ride-simulator --region=$REGION`. |
