# Tutorial: Enabling Required APIs
## AlphaFold 3 Cluster - Dry Run Documentation

**Completed**: 2025-10-28
**Project ID**: `af3-cluster-dryrun`

---

## Accessing the API Library

1. Open the main menu (☰ hamburger icon)
2. Navigate to **APIs & Services** → **Library**

---

## Enabling APIs via Web Console

### General Process

For each API:
1. Click **"+ Enable APIs and services"** button
2. Use the search box to find the API by name
3. Click on the API from search results
4. Click **"Enable"** button
5. Wait for enablement to complete (takes some time)
6. Click back arrow to return to search page
7. Repeat for next API

### Important Notes

- API names in the console use **English names with spaces**
- These don't match the gcloud service names exactly
- Some APIs may already be enabled
- Search returns multiple results - select carefully

---

## APIs Enabled

### 1. Compute Engine API
- Search term: "Compute Engine API"
- Status: Not enabled, turned on
- gcloud equivalent: `compute.googleapis.com`

### 2. Cloud Storage API
- Search term: "Cloud Storage API"
- Status: Already enabled
- gcloud equivalent: `storage.googleapis.com`

### 3. Cloud Resource Manager API
- Search term: "Cloud Resource Manager"
- Status: Not enabled, turned on
- gcloud equivalent: `cloudresourcemanager.googleapis.com`

### 4. IAM (Identity and Access Management)
- Search term: "IAM"
- **Important**: Returns two confusing results
  - ✓ Select: **"Identity and Access Management (IAM) API"**
  - ✗ NOT: "IAM Service Account Credentials API"
- gcloud equivalent: `iam.googleapis.com`

### 5. Service Usage API
- Search term: "Service Usage API"
- Status: Already enabled
- gcloud equivalent: `serviceusage.googleapis.com`

### 6. Cloud Filestore API
- Search term: "Cloud Filestore"
- Status: Enabled
- gcloud equivalent: `file.googleapis.com`

### 7. Cloud Logging API
- Search term: "Cloud Logging API"
- Status: Already enabled
- gcloud equivalent: `logging.googleapis.com`

### 8. Cloud Monitoring API
- Search term: "monitoring.googleapis.com" or "Cloud Monitoring"
- Status: Enabled
- Note: Required for monitoring resources

### 9. Cloud Deployment Manager V2 API
- Search term: "Cloud Deployment Manager"
- Status: Enabled
- gcloud equivalent: `deploymentmanager.googleapis.com`

### 10. Stackdriver API
- Search term: "Stackdriver"
- Status: Not enabled, turned on
- gcloud equivalent: `stackdriver.googleapis.com`
- Note: Required for cluster toolkit validation

---

## APIs That Were Already Enabled

- Cloud Storage API
- Service Usage API
- Cloud Logging API

---

## Common Issues

**Multiple search results**: When searching "IAM", select "Identity and Access Management (IAM) API", not "IAM Service Account Credentials API"

**Enablement takes time**: Wait for the enable process to complete before moving to next API

**API names don't match gcloud**: Console uses human-readable names, gcloud uses service endpoints

---

**Document Version**: 1.0
**Last Updated**: 2025-10-28