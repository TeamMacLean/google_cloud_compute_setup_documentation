# Tutorial: Building Cluster Toolkit and Setting Up Credentials
## AlphaFold 3 Cluster - Dry Run Documentation

**Completed**: 2025-10-28
**Project ID**: `af3-cluster-dryrun`

---

## Build the gcluster Binary

Navigate to the Cluster Toolkit directory:
```bash
cd ~/Desktop/google_cloud_compute_setup_documentation/cluster-toolkit
```

Build the gcluster tool:
```bash
make
```

Wait for build to complete.

**Note**: Requires Go to be installed (see `tutorial_gcloud_installation.md`).

### Verify

```bash
./gcluster version
```

Should show version information.

---

## Set Up Application Default Credentials

Application Default Credentials (ADC) allow tools like Terraform and gcluster to access Google Cloud without interactive authentication.

Required for: Building terraform configs with gcluster.

---

## Authentication Process

### Step 1: Start Authentication (Terminal 1)

```bash
gcloud auth application-default login --no-browser
```

This outputs instructions and a long command starting with:
```
gcloud auth application-default login --remote-bootstrap="..."
```

Keep this terminal open.

### Step 2: Run Bootstrap Command (Terminal 2)

Open a new terminal and copy/paste the entire `--remote-bootstrap` command.

Answer: `y` when prompted "Proceed (y/N)?"

Browser opens for authentication.

### Step 3: Authenticate in Browser

**CRITICAL**: Select ALL scopes/permissions.

Even if checkboxes appear selected, **click or verify each one**:
- cloud-platform
- userinfo.email
- sqlservice.login
- openid

Click "Allow" or "Continue".

Browser shows a URL like:
```
https://localhost:8085/?state=...&code=...&scope=...
```

Copy this entire URL.

### Step 4: Complete Authentication (Terminal 1)

Return to Terminal 1 (still waiting).

Paste the copied URL at the prompt:
```
Enter the output of the above command: [PASTE URL HERE]
```

Press Enter.

---

## Success Output

```
Credentials saved to file: [/Users/macleand/.config/gcloud/application_default_credentials.json]

These credentials will be used by any library that requests Application Default Credentials (ADC).

Quota project "af3-cluster-dryrun" was added to ADC...
```

---

## Common Issues

**Error: "Scope has changed"**
- Cause: Not all scopes were selected in browser
- Solution: Run again, ensure ALL permissions checked

**Error: "could not find application default credentials"**
- Cause: ADC not set up yet
- Solution: Complete this tutorial first

---

## Verify

Check credentials file exists:
```bash
ls ~/.config/gcloud/application_default_credentials.json
```

Should show the file path.

---

**Document Version**: 1.0
**Last Updated**: 2025-10-28