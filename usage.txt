# DefectDojo + Trivy: Setup Guide (from scratch)

Run DefectDojo on a Linux VM with Docker, scan a container image with Trivy and import the results to view them as dashboards and charts.

Tested with DefectDojo 3.6.201 (Community Edition), Docker Compose v2, Ubuntu VM with Jenkins already on port 8080, so DefectDojo uses **8081**.

## What each tool does

| Tool | Role |
|---|---|
| Trivy | Scans the image and writes a vulnerability report (JSON) |
| Syft | Lists the packages in an image (SBOM) |
| Grype | Scans an SBOM for vulnerabilities |
| DefectDojo | Collects scanner reports and tracks findings (does not scan) |

Flow: **image → Trivy → `trivy-report.json` → DefectDojo**.
SBOM flow: **image → Syft/Trivy → SBOM → Grype → `grype-report.json` → DefectDojo**.

## 1. Prerequisites

- Linux VM with Docker and the Docker Compose plugin (`docker compose version` works)
- Your user in the `docker` group (`docker ps` works without sudo)
- Git
- Spare RAM next to Minikube/Jenkins. DefectDojo runs several containers, so give the VM extra memory if it slows down.
- Trivy installed. Follow the official install docs: https://trivy.dev/
- Optional for SBOM scanning: Syft and Grype, from https://github.com/anchore/syft and https://github.com/anchore/grype

## 2. Install DefectDojo

```bash
git clone https://github.com/DefectDojo/django-DefectDojo
cd django-DefectDojo
./docker/docker-compose-check.sh

# Port 8080 is used by Jenkins, so use 8081
echo "DD_PORT=8081" >> .env
# If 8443 is also busy: echo "DD_TLS_PORT=8444" >> .env

docker compose build
docker compose up -d
```

The first start can take up to 3 minutes. Watch it, then get the admin password:

```bash
docker compose logs -f initializer          # Ctrl+C when finished
docker compose logs initializer | grep "Admin password:"
docker compose ps                           # all containers should be up
```

Open `http://localhost:8081` (or `http://VM-IP:8081`; allow port 8081 in the firewall if needed). Log in as `admin`, then change the password.

> The README at https://github.com/DefectDojo/django-DefectDojo is the source of truth. Older versions use `./dc-build.sh` and `./dc-up-d.sh postgres-redis` instead.

### Start, stop, remove

```bash
docker compose stop        # stop, keep data
docker compose start       # start again
docker compose down        # remove containers, keep data
# docker compose down -v   # DELETES ALL DATA, avoid
```

## 3. Create the structure in the UI

Newer versions call a *Product* an **Asset** and a *Product Type* an **Organization**.

1. **Organization:** open `http://localhost:8081/product/type`, click **Add Organization**, name it `Engineering`. (A fresh install may have none, and Add Asset fails without one.)
2. **Asset:** **Assets → Add Asset**. Name `resume-ats-checker`, add a description, choose `Engineering`, save.
3. **Engagement:** open the asset, add an **Engagement** named `Image Scan`, and open it.

## 4. Create the scan reports

Replace the image name with yours.

```bash
# Vulnerability report (import this into DefectDojo as "Trivy Scan")
trivy image -f json -o trivy-report.json YOUR_IMAGE:TAG

# SBOM (a package list, NOT importable as a Trivy scan)
trivy image --format spdx-json --output spdx.json YOUR_IMAGE:TAG

# Optional: scan the SBOM with Grype, then import as "Anchore Grype"
grype sbom:./spdx.json -o json > grype-report.json
```

A clean image gives an empty report. For a demo with real findings, scan an older image:

```bash
trivy image -f json -o old.json node:18
```

| File | Import? | Scan type in DefectDojo |
|---|---|---|
| `trivy-report.json`, `old.json` | Yes | Trivy Scan |
| `grype-report.json` | Yes | Anchore Grype |
| `spdx.json` | No (no vulnerabilities in it) | none |

## 5. Import the report

**UI:** open the engagement → **Import Scan Results** → choose the scan type → pick the file → **Import**.

**API:** get the token from your profile → **API v2 Key**.

```bash
curl "http://localhost:8081/api/v2/import-scan/" \
  -H "Authorization: Token YOUR_TOKEN" \
  -F "scan_type=Trivy Scan" \
  -F "file=@trivy-report.json" \
  -F "product_name=resume-ats-checker" \
  -F "engagement_name=Image Scan" \
  -F "auto_create_context=true"
```

To scan the same image again later, use `/api/v2/reimport-scan/` with the same fields plus `-F "test_title=Trivy"`. It updates one test and doesn't create duplicates.

## 6. See the charts

- **Dashboard:** severity totals, the severity donut chart and monthly severity trend.
- **Metrics** (left menu, open the submenu): severity and trend charts with filters.
- **Findings → All Findings:** table with CVE, package and fixed version. Filter by severity or status.
- Charts need findings and several dates. Import an older image first, then a rebuilt one, to show findings closing.

## 7. Screenshots for your README and portfolio

1. Dashboard with the severity charts
2. All Findings table
3. Import screen with "Trivy Scan" selected

## Troubleshooting

| Problem | Fix |
|---|---|
| Port already in use | Set `DD_PORT` (and `DD_TLS_PORT`) in `.env`, then `docker compose down` and `docker compose up -d` |
| "Add Asset" does nothing | Create an Organization first (step 3). Check the error text on the form. |
| Page won't open | `docker compose ps` and wait for the initializer to finish |
| Server errors | `docker compose logs --tail=30 uwsgi` |
| Import is empty | The image has no findings, or the wrong scan type was chosen |
| Can't find the admin password | `docker compose logs initializer \| grep "Admin password:"` |
| VM is slow or freezes | Add RAM, or `docker compose stop` when not in use |

## Interview summary

> DefectDojo is a vulnerability management platform. It collects scanner results such as Trivy and Grype, deduplicates findings, tracks their status and shows severity dashboards. I generated Trivy JSON reports and imported them manually. I did not integrate it into the pipeline.
