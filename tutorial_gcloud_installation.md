# Tutorial: Installing and Configuring gcloud CLI
## AlphaFold 3 Cluster - Dry Run Documentation

**Completed**: 2025-10-28
**Account**: dan.maclean.tsl@gmail.com
**Project ID**: `af3-cluster-dryrun`

---

## Install gcloud CLI

```bash
brew install --cask google-cloud-sdk
```

Wait for installation to complete (few minutes).

---

## Initialize and Authenticate

```bash
gcloud init
```

### Prompts and Responses:

1. **Network diagnostic check**: Runs automatically
2. **"Would you like to sign in (Y/n)?"**: Enter `y`
3. **Browser opens**: Sign in with your Google account
4. **"Pick cloud project to use"**: Select your project (e.g., option 1 for `af3-cluster-dryrun`)
5. **"Do you want to configure a default Compute Region and Zone? (Y/n)?"**: Enter `y`
6. **"Which Google Compute Engine zone..."**: Enter `9` for us-central1-a (or choose zone in your region)

Done. Configuration is complete.

---

## Verify

```bash
gcloud config list
```

Should show:
- Account: your Google account
- Project: af3-cluster-dryrun
- Region: us-central1
- Zone: us-central1-a

---

## Install Terraform

```bash
brew install terraform
```

Wait for installation to complete.

**Note**: Homebrew shows deprecation warning about Terraform license change. Version 1.5.7 (last open-source version) will be installed. This version works fine for our purposes.

### Verify

```bash
terraform version
```

Should show: Terraform v1.5.7 (or similar)

---

## Install Git

Check if already installed:
```bash
git --version
```

If not installed, install via Homebrew:
```bash
brew install git
```
### Verify

```bash
git --version
```

Should show Git version number.

---

## Install Go

Required for building the Cluster Toolkit `gcluster` binary.

```bash
brew install go
```

### Verify

```bash
go version
```

Should show Go version number.

---

**Document Version**: 1.4
**Last Updated**: 2025-10-28