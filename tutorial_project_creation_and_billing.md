# Tutorial: Project Creation and Billing Linking
## AlphaFold 3 Cluster - Dry Run Documentation

**Completed**: 2025-10-28
**Account used**: dan.maclean.tsl@gmail.com (existing work Google account)
**Project ID created**: `af3-cluster-dryrun`

---

## Overview

This document covers creating a new GCP project and linking it to a billing account. These are essential steps before deploying any resources.

---

## Part 1: Creating a New Project

### Step 1: Open the Project Picker

1. In the GCP Console, look at the top navigation bar
2. Click on **"My First Project"** (or whatever your current project name is)
   - This is the **Project Picker** dropdown
   - ⚠️ **Important**: It's not clearly labeled - easy to miss that this is where you create projects

### Step 2: Create New Project

1. In the Project Picker dialog that opens, click **"New Project"** (usually in top right of dialog)

2. Fill in the project details:
   - **Project name**: Enter a descriptive name
     - Example: `af3-cluster-dryrun`
     - Use lowercase, hyphens, descriptive terms

   - **Project ID**: Auto-generated based on name
     - ⚠️ **Critical**: This ID is globally unique across all of GCP
     - Can customize it before creating if desired
     - **Cannot be changed after creation**
     - **RECORD THIS ID** - you'll need it constantly

   - **Organization**: Leave as "No organization" (for personal accounts)

   - **Location**: Leave default (No organization)

3. Click **"Create"**

4. Wait for project creation (10-30 seconds)
   - You'll see a notification when complete

### Step 3: Switch to New Project

⚠️ **Important**: GCP does **not** automatically switch to your newly created project!

1. Click the **Project Picker** again (top navigation bar)
2. Find and select your new project from the list
   - Look for: `af3-cluster-dryrun` (or your project name)
3. Verify the top bar now shows your new project name

**If you skip this step**, all subsequent actions will happen in your old project!

---

## Part 2: Linking Billing to Project

Projects must have billing enabled to use resources (compute, storage, etc.).

### Our Experience: Automatic Linking

In our case, billing was linked automatically to the new project because we had already set up a billing account.

### How to Verify and Manage Billing Linkage

#### Method: Via Account Management

1. From the GCP Console, click **"Home"** (☰ menu → Home)

2. Navigate to the main **Billing** page:
   - ☰ Menu → Billing

3. Scroll to the **bottom of the billing page**

4. Look for **"Account Management"** section

5. Click on **"Account Management"** or similar option

6. Here you will see **"Projects linked to this billing account"**
   - You should see your new project: `af3-cluster-dryrun`
   - If it appears here, billing is successfully linked
   - If it doesn't appear, you need to link it manually

### If You Need to Link Manually

If your project doesn't appear in the linked projects list:

1. In the Billing page, look for **"My Projects"** or **"Link a billing account"**
2. Find your project in the list
3. Select the billing account to link
4. Click **"Set account"** or **"Link"**

### Verify Billing is Active

1. Go to your project dashboard (☰ Menu → Home, ensure correct project selected)
2. You should NOT see warnings about billing being disabled
3. Optional: Try to enable an API - if billing isn't linked, you'll get an error

---

## Critical Information to Record

**Document these values** - you'll need them throughout the setup:

```
Project Name:          af3-cluster-dryrun (or your chosen name)
Project ID:            af3-cluster-dryrun (RECORD THIS!)
Created Date:          2025-10-28
Billing Account:       [Name of billing account linked]
Google Account:        dan.maclean.tsl@gmail.com
```

**Why Project ID is Critical**:
- Used in all gcloud commands: `gcloud config set project PROJECT_ID`
- Used in Terraform configurations
- Used in API calls and resource naming
- Cannot be changed once created
- Must be globally unique

---

## Key Points Learned

1. **Project Picker not obviously labeled** - look for current project name at top of console
2. **Must manually switch** to new project after creation - not automatic
3. **Project ID must be recorded** - used everywhere, cannot be changed
4. **Billing may link automatically** if billing account already exists
5. **Verify billing linkage** via Billing → Account Management → Projects linked to billing account

---

## Common Issues

### Issue: Can't find where to create project
- **Solution**: Click on the project name at the very top of the console (the Project Picker)

### Issue: Created project but still see old project
- **Solution**: Click Project Picker again and manually select your new project

### Issue: Billing not linked
- **Solution**: Go to Billing → Account Management, find your project, link billing account

### Issue: Project ID taken
- **Solution**: Project IDs are globally unique - choose a more specific ID with your initials or random numbers

---

## Checklist

After completing these steps, verify:

- [ ] New project created with descriptive name
- [ ] Project ID recorded and saved
- [ ] Manually switched to new project (verify top bar shows correct project)
- [ ] Billing linked to project (verified in Account Management)
- [ ] No billing warnings on project dashboard

---

## Next Steps

With project created and billing linked, you're ready to:
- Enable required APIs
- Request resource quotas
- Install local tools (gcloud CLI)
- Configure the cluster

Proceed to: **Tutorial: Enabling APIs and Requesting Quotas**

---

## Time Taken

- Project creation: ~5 minutes
- Finding billing linkage verification: ~5 minutes
- Verifying and documenting: ~5 minutes
- **Total**: ~15 minutes

---

**Document Version**: 1.0
**Last Updated**: 2025-10-28
**Validated By**: Dan MacLean (dry run execution)
**Status**: Complete and tested