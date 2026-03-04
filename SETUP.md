# Faraday Setup Guide

Complete guide for setting up and running Faraday locally or in production.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Quick Start (Docker Compose - Recommended)](#quick-start-docker-compose---recommended)
- [Alternative Installation Methods](#alternative-installation-methods)
- [Verifying Installation](#verifying-installation)
- [Useful Commands](#useful-commands)
- [Troubleshooting](#troubleshooting)
- [First Steps After Login](#first-steps-after-login)
- [Configuration & Customization](#configuration--customization)
- [Resources](#resources)

---

## Prerequisites

Before running Faraday, ensure you have the following installed:

### Required

- **Docker** (v20.10+) - [Install Docker](https://docs.docker.com/get-docker/)
- **Docker Compose** (v1.29+) - [Install Docker Compose](https://docs.docker.com/compose/install/)
- **At least 2GB** of available disk space
- **Available ports**: 5985 (Faraday), 5432 (PostgreSQL), 6379 (Redis)

### Optional

- **Git** (for cloning) - [Install Git](https://git-scm.com/downloads)
- **Python 3.8+** (for running from source)

### System Requirements

| Component | Requirement |
|-----------|------------|
| RAM | 2GB minimum, 4GB+ recommended |
| Disk Space | 2GB for Docker images + data |
| OS | Linux, macOS, Windows (with Docker Desktop) |
| Browser | Chrome, Firefox, Safari (modern versions) |

---

## Quick Start (Docker Compose - Recommended)

### Step 1: Get the Project

**Option A: Clone from GitHub**
```bash
git clone https://github.com/KINGKK-Official/Faraday.git
cd Faraday
```

**Option B: Download ZIP**
1. Go to GitHub repository
2. Click **Code** → **Download ZIP**
3. Extract the ZIP file
4. Open terminal/PowerShell in the extracted folder

### Step 2: Start Faraday

```bash
docker-compose up -d
```

This command will:
- ✅ Download Docker images (PostgreSQL, Redis, Faraday)
- ✅ Create and initialize the database
- ✅ Start PostgreSQL database container
- ✅ Start Redis cache container
- ✅ Start Faraday web server
- ✅ Start background worker for processing tasks

**Expected Output:**
```
[+] Running 4/4
 ✔ Container faraday_redis   Started                                       1.1s 
 ✔ Container faraday_db      Started                                       1.1s 
 ✔ Container faraday_server  Healthy                                      42.3s 
 ✔ Container faraday_worker  Started                                      42.9s 
```

### Step 3: Wait for Startup

⏳ **First-time startup takes 1-2 minutes** as the database initializes. The health check will confirm when services are ready.

### Step 4: Access Faraday

Open your web browser and navigate to:

```
http://localhost:5985
```

### Step 5: Login

You'll see the login screen. Use these credentials:

- **Username:** `faraday`
- **Password:** (See next step)

### Step 6: Get Your Admin Password

The password is auto-generated and shown in the server logs. Retrieve it with:

**Windows (PowerShell):**
```powershell
docker-compose logs faraday-server | Select-String "Admin user created"
```

**macOS/Linux:**
```bash
docker-compose logs faraday-server | grep "Admin user created"
```

You'll see output like:
```
faraday_server | Admin user created with username: faraday password: fj+MLcy'sVxT<
```

**Copy the password exactly** (it may contain special characters like quotes and symbols).

### Step 7: Login

1. Enter username: `faraday`
2. Paste the password from the logs
3. Click Login

✅ You're now in Faraday!

---

## Alternative Installation Methods

### Option 1: Running from Source (For Developers)

If you want to modify the code and run it directly:

#### Prerequisites
- Python 3.8+
- PostgreSQL 12+ running separately
- Redis running separately

#### Installation Steps

**1. Create Virtual Environment**

Windows (PowerShell):
```powershell
python -m venv faraday_venv
.\faraday_venv\Scripts\Activate.ps1
```

macOS/Linux:
```bash
python3 -m venv faraday_venv
source faraday_venv/bin/activate
```

**2. Install Dependencies**
```bash
pip install -r requirements.txt
pip install -r requirements_extras.txt
```

**3. Configure Database Connection**

Set environment variables:

Windows (PowerShell):
```powershell
$env:PGSQL_HOST="localhost"
$env:PGSQL_USER="postgres"
$env:PGSQL_PASSWD="postgres"
$env:PGSQL_DBNAME="faraday"
```

macOS/Linux:
```bash
export PGSQL_HOST="localhost"
export PGSQL_USER="postgres"
export PGSQL_PASSWD="postgres"
export PGSQL_DBNAME="faraday"
```

**4. Initialize Database**
```bash
faraday-manage initdb
```

**5. Start Faraday Server**
```bash
faraday-server
```

Access at: `http://localhost:5985`

### Option 2: Using pip (Simple Installation)

For a quick standalone installation:

```bash
pip install faradaysec
faraday-manage initdb
faraday-server
```

**Note:** This requires PostgreSQL to be running separately.

### Option 3: Binary Packages (Debian/RPM)

For Ubuntu/Debian systems:

```bash
sudo apt update
sudo apt install faraday-server_amd64.deb
sudo systemctl start faraday-server
```

For RPM-based systems:

```bash
sudo rpm -i faraday-server.rpm
sudo systemctl start faraday-server
```

---

## Verifying Installation

### Check All Services Are Running

```bash
docker-compose ps
```

Expected output (all should be "running" or "healthy"):
```
NAME              COMMAND                 SERVICE    STATUS
faraday_redis     redis-server            redis      Up (healthy)
faraday_db        postgres                db         Up (healthy)
faraday_server    /entrypoint.sh          server     Up (healthy)
faraday_worker    faraday-worker          worker     Up
```

### Test API Endpoint

```bash
curl http://localhost:5985/_api/config
```

Expected response:
```json
{"version": "5.21.0", "maintenance": false}
```

### View Full Logs

```bash
docker-compose logs
```

---

## Useful Commands

### Container Management

```bash
# View status of all containers
docker-compose ps

# View real-time logs from all services
docker-compose logs -f

# View logs from specific service
docker-compose logs -f faraday-server
docker-compose logs -f faraday_db
docker-compose logs -f faraday_worker

# Stop all services (data preserved)
docker-compose stop

# Start stopped services
docker-compose start

# Restart all services
docker-compose restart

# Stop and remove containers (data preserved)
docker-compose down

# Stop and remove everything, including data volumes
docker-compose down -v
```

### User Management

```bash
# Change admin password
docker-compose exec faraday-server faraday-manage change-password

# Create new user
docker-compose exec faraday-server faraday-manage create-user --username newuser

# List all users
docker-compose exec faraday-server faraday-manage list-users
```

### Database

```bash
# Access PostgreSQL directly
docker-compose exec db psql -U postgres -d faraday

# Backup database
docker-compose exec db pg_dump -U postgres -d faraday > faraday_backup.sql

# Restore database
docker-compose exec -T db psql -U postgres -d faraday < faraday_backup.sql
```

### Development/Debugging

```bash
# Rebuild containers (uses local code)
docker-compose build

# Run with local source code (uncomment in docker-compose.yaml)
# volumes:
#   - "path_to/faraday/cloned/repo:/src"
docker-compose down
docker-compose up -d

# View worker tasks
docker-compose logs -f faraday_worker
```

---

## Troubleshooting

### Problem: "Invalid username or password"

**Symptoms:** Can't login even with correct credentials

**Solutions:**
1. Verify the password from logs:
   ```bash
   docker-compose logs faraday-server | grep "Admin user created"
   ```

2. Password contains special characters - copy it exactly, including quotes, symbols, etc.

3. Reset the password:
   ```bash
   docker-compose exec faraday-server faraday-manage change-password
   ```

4. If all else fails, reset everything:
   ```bash
   docker-compose down -v
   docker-compose up -d
   # Wait 2 minutes, then check logs for new password
   ```

---

### Problem: Port Already in Use

**Symptoms:** Error like `bind: address already in use`

**Solution:** Change the port in `docker-compose.yaml`:

Find this line:
```yaml
ports:
  - "5985:5985"
```

Change to:
```yaml
ports:
  - "5986:5985"  # Now access at http://localhost:5986
```

Then restart:
```bash
docker-compose down
docker-compose up -d
```

---

### Problem: Services won't start / Keep restarting

**Symptoms:** `docker-compose ps` shows containers restarting

**Solutions:**
1. Check logs for errors:
   ```bash
   docker-compose logs faraday-server
   ```

2. Ensure enough disk space:
   ```bash
   docker system df
   ```

3. Check memory usage:
   ```bash
   docker stats
   ```

4. Reset with clean slate:
   ```bash
   docker-compose down -v
   docker system prune -a
   docker-compose up -d
   ```

---

### Problem: Database connection errors

**Symptoms:** Errors like `could not connect to database`

**Solutions:**
1. Check if PostgreSQL container is running:
   ```bash
   docker-compose ps
   ```

2. View database logs:
   ```bash
   docker-compose logs faraday_db
   ```

3. Restart database:
   ```bash
   docker-compose restart db
   docker-compose restart faraday-server
   ```

4. Reset database (destroys all data):
   ```bash
   docker-compose down -v
   docker-compose up -d
   ```

---

### Problem: Slow startup / High memory usage

**Symptoms:** Takes very long to start, or consumes lots of RAM

**Solutions:**
1. Limit Docker memory in Docker Desktop settings
2. Close unnecessary applications
3. Check background processes: `docker stats`
4. Consider running on a machine with more resources

---

### Problem: "Connection refused" errors

**Symptoms:** Can't access http://localhost:5985

**Solutions:**
1. Verify Faraday is running:
   ```bash
   docker-compose ps
   ```

2. Wait for startup - first-time can take 1-2 minutes
3. Check firewall isn't blocking port 5985
4. Try accessing with IP instead: `http://127.0.0.1:5985`
5. View Faraday logs:
   ```bash
   docker-compose logs faraday-server
   ```

---

## First Steps After Login

### 1. Create a Workspace

A workspace is where you organize vulnerabilities for a specific project or client.

1. Go to **Workspaces** menu
2. Click **New Workspace**
3. Enter workspace name (e.g., "Client A - 2024")
4. Click Create

### 2. Upload Scan Results

Import vulnerability data from scanning tools:

1. Inside workspace, go to **Manage** → **Import Data**
2. Click **Upload File**
3. Select a file from:
   - [Nmap XML](https://nmap.org/)
   - [Burp Suite](https://portswigger.net/burp) XML/JSON
   - [OWASP ZAP](https://www.zaproxy.org/) XML
   - [Qualys](https://www.qualys.com/) XML
   - [Nessus](https://www.tenable.com/products/nessus) .nessus
   - And 80+ other formats

4. Click **Import**
5. Wait for processing (shows in **Activity Feed**)

### 3. View Dashboard

See vulnerability statistics and trends:

1. Go to **Dashboard**
2. View charts for:
   - Vulnerability counts by severity
   - Top affected hosts
   - Trending vulnerabilities
   - Open vs closed issues

### 4. Manage Vulnerabilities

Work with imported findings:

1. Go to **Vulnerabilities**
2. Filter by severity, status, type
3. Click on a vulnerability to:
   - Add evidence
   - Write comments
   - Change status (Open, Closed, Confirmed)
   - Assign to team member

### 5. Add Team Members

For team collaboration:

1. Go to **Settings** → **Users**
2. Click **New User**
3. Enter username and password
4. Set role (Admin, Analyst, Manager)
5. Click Create

### 6. Generate Reports

Create compliance/executive reports:

1. Go to **Reports**
2. Choose report template:
   - Executive Summary
   - Detailed Findings
   - Compliance Report
   - Trends Report

3. Configure filters and options
4. Click **Generate**
5. Download as PDF/Excel

---

## Configuration & Customization

### Change Security Settings

Edit `docker-compose.yaml` environment variables:

```yaml
environment:
  - PGSQL_USER=postgres
  - PGSQL_PASSWD=your_secure_password
  - PGSQL_HOST=db
  - PGSQL_DBNAME=faraday
  - REDIS_SERVER=redis
```

### Enable HTTPS

For production, configure SSL:

1. Place SSL certificates in a folder
2. Update `docker-compose.yaml`:
   ```yaml
   volumes:
     - ./certs:/home/faraday/certs
   ```
3. Configure in Faraday settings

### Customize Port

Change the exposed port in `docker-compose.yaml`:

```yaml
ports:
  - "8080:5985"  # Access at http://localhost:8080
```

### Use External Database

Instead of containerized PostgreSQL:

1. Comment out `db` service in `docker-compose.yaml`
2. Update environment variables:
   ```yaml
   environment:
     - PGSQL_HOST=your.external.db.com
     - PGSQL_USER=dbuser
     - PGSQL_PASSWD=dbpassword
   ```

### Integrate with CI/CD

#### GitHub Actions Example

```yaml
name: Security Scan
on: [push]
jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Run Security Scan
        run: |
          faraday-cli upload burp-scan.xml --workspace "GitHub Actions"
```

---

## Resources

### Official Links

- 🌐 **Website**: https://www.faradaysec.com
- 📚 **Documentation**: https://docs.faradaysec.com
- 🔌 **API Reference**: https://api.faradaysec.com
- 🐙 **GitHub Repository**: https://github.com/infobyte/faraday
- 🔧 **Plugins**: https://github.com/infobyte/faraday_plugins

### Community

- 🐛 **Issue Tracker**: https://github.com/infobyte/faraday/issues
- 💬 **Discussions**: https://github.com/infobyte/faraday/discussions
- 🐦 **Twitter**: [@faradaysec](https://twitter.com/faradaysec)

### Related Tools

- **Faraday CLI** - Command-line interface: https://github.com/infobyte/faraday-cli
- **Faraday Agents** - Distributed scanning: https://github.com/infobyte/faraday_agent_dispatcher
- **Faraday Plugins** - Tool integrations: https://github.com/infobyte/faraday_plugins

### Learning Resources

- 📖 **Installation Guide**: https://docs.faradaysec.com/Install-guide/
- 🎓 **User Guide**: https://docs.faradaysec.com/User-guide/
- ❓ **FAQ**: https://docs.faradaysec.com/FAQ/
- 🎥 **Video Tutorials**: https://www.youtube.com/c/FaradaySec

---

## Getting Help

If you run into issues:

1. **Check the logs** first:
   ```bash
   docker-compose logs -f
   ```

2. **Search existing issues**: https://github.com/infobyte/faraday/issues

3. **Create a new issue** with:
   - What you tried
   - Full error message/logs
   - Your OS and Docker version
   - Steps to reproduce

4. **Ask in discussions**: https://github.com/infobyte/faraday/discussions

---

## Next Steps

Now that Faraday is running:

✅ Login and explore the web interface  
✅ Create your first workspace  
✅ Upload a sample scan  
✅ Invite team members  
✅ Read the [official documentation](https://docs.faradaysec.com)  
✅ Check out [plugins](https://github.com/infobyte/faraday_plugins) for tool integrations  

Happy vulnerability hunting! 🛡️
