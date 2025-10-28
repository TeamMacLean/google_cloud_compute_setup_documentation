# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this folder.

---

## Documentation Approach

This project involves creating comprehensive, actionable tutorials through an iterative "do then document" process. The following guidelines ensure documentation is practical, concise, and user-friendly.

### Core Principles

**1. Execute First, Document Second**
- Perform each step yourself first
- Record actual commands used and outputs received
- Document real problems encountered and solutions
- Capture non-obvious UI elements and gotchas

**2. Write for the Next User**
- Assume technical competence but no domain expertise
- Explain *why* steps are needed, not just *what* to do
- Highlight blocking dependencies (e.g., quota approval required)
- Note time expectations for each phase

**3. Be Concise and Factual**
- Minimal explanatory prose - focus on actions
- Use imperative voice ("Run this", "Click here")
- No repetition of concepts already explained
- No unnecessary superlatives or praise

---

## Documentation Patterns (Good Practices)

### Structure
- **One tutorial per major task** (budget setup, quota requests, etc.)
- **Master README** that outlines workflow and links all tutorials
- **Numbered tutorials** in execution order
- **Clear prerequisites** at start of each tutorial

### Content
- **Commands first**: Show exact commands/clicks
- **Expected output**: Include what success looks like
- **Troubleshooting**: Document actual errors encountered
- **Verification steps**: How to confirm success
- **No fluff**: Avoid: "Great!", "Excellent!", "This is important because..."

### Format
```markdown
## Task Name

Command/action:
`concrete command here`

Expected result:
Brief description of success state

Common issues:
- Error message → Solution
```

### Key Information
- **Record critical values**: Project IDs, regions, bucket names
- **Highlight non-obvious steps**: "Must select ALL scopes even when they appear selected"
- **Note time delays**: "Takes 2-5 business days"
- **Link related docs**: Reference quota tutorial when discussing configuration

---

## Anti-Patterns (Avoid These)

### Verbosity
❌ **Bad**: "Now we need to think about quotas. Quotas are really important because Google uses them to manage resource allocation across all users. Without proper quotas, you won't be able to deploy your cluster, which would be frustrating. Let me explain what quotas are in detail..."

✓ **Good**: "Request quotas before deployment. Takes 2-5 days for approval. Cannot create VMs without quota."

### Speculation About Next Steps
❌ **Bad**: "Next you might want to configure the cluster, or perhaps test the deployment, or maybe review the costs..."

✓ **Good**: "Next tutorial: `tutorial_cluster_configuration.md`"

### Unnecessary Planning Sections
❌ **Bad**: Including "Next Steps" or "What We'll Do" when the tutorial just covers what was done

✓ **Good**: State what was accomplished, reference what comes next

### Tutorial Discussion
❌ **Bad**: "The reader should understand that project IDs are important and they'll use them frequently throughout the process..."

✓ **Good**: "Record project ID - used in all subsequent commands"

### Repeating Context
❌ **Bad**: Re-explaining what GCS buckets are in every tutorial that mentions them

✓ **Good**: Explain once in README or first mention, reference later: "See README for GCS bucket explanation"

---

## Tone and Audience

### Target Audience
- Technical users (scientists, researchers, sysadmins)
- Domain expertise in their field
- Limited or no cloud computing experience
- Comfortable with command line
- Need practical, actionable guidance

### Appropriate Tone
- Professional and direct
- Factual, not conversational
- Respectful of user's time
- No emotional language or encouragement phrases
- Technical accuracy over friendliness

### Voice
- **Imperative**: "Run this command", "Click Enable", "Enter your project ID"
- **Not instructional**: Avoid "Now we need to...", "Let's configure..."
- **Not tutorial-speak**: Avoid "In this section, we will...", "As we can see..."

---

## Workflow Approach

### Iterative Documentation
1. **Plan phase**: Outline what needs doing (minimal doc)
2. **Execute phase**: User performs steps, reports back
3. **Document phase**: Create concise tutorial from actual experience
4. **Refine phase**: User provides feedback, doc updated

### Feedback Integration
- User says: "This step was confusing" → Add clarification
- User says: "I had to do X first" → Update prerequisites
- User says: "Too much discussion" → Strip to bare facts
- User says: "What about Y?" → Add new tutorial

### Version Control
- Mark documents with version and date
- Note "Planning" vs "Complete" status
- Update master README when new tutorials added

---

## Project-Specific Objectives

### AlphaFold 3 on Google Cloud - Dry Run

Our objective is to build a google compute cloud instance to perform one million structural interaction predictions using AlphaFold 3

## Background

 - We have $200000 google credits to play with, which came from a competitive grant. 
 - WE have no experience with building a google compute cloud
 - We do have experience with running AlphaFold3
 - We do have a working pipeline on our current HPC that we can transfer including precommputed MSAs.
 - The account holding the credits is the kamounlab account
 - We have some support from our institutes research computing team who build and maintain our local HPC which runs slurm, but who do not have extensive experience with clouds

## Previous research

We have discussed the broad strokes with AI and have this basic understanding. Below is a chat we have had

```
I need to set up a very large compute cluster on google cloud infrastructure, we want to run many (1000s) of AlphaFold 3 runs. Can you help with describing that process to me. I am qualified in bioinformatics but no experience with cloud provisionArchitecting cloud infrastructure for massive AlphaFold computations.The user is asking about setting up a large compute cluster on Google Cloud Platform (GCP) for running thousands of AlphaFold 3 jobs. They have bioinformatics expertise but no cloud experience, so I need to provide clear, practical guidance.
Let me think about what they need:

Understanding of AlphaFold 3's computational requirements
GCP infrastructure setup for large-scale parallel processing
Best practices for batch job management
Cost considerations
Practical steps to get started

Since AlphaFold 3 was released in 2024 (after my knowledge cutoff in January 2025), I should have some information about it. However, let me check if I need to search for the most current information about AlphaFold 3 specifically, especially regarding:

Specific computational requirements
Official Google Cloud deployment options
Best practices for large-scale deployments

Actually, I do know about AlphaFold 3 - it was released by Google DeepMind in May 2024. However, for setting up a large-scale cluster with specific requirements and best practices, I should search for current documentation and deployment guides, especially since:

Cloud services and their offerings change frequently
There may be official Google Cloud solutions or templates specifically for AlphaFold 3
Best practices for large-scale deployment may have evolved

Let me search for current information about deploying AlphaFold 3 at scale on GCP.I'll help you set up a large-scale AlphaFold 3 cluster on Google Cloud! Let me first search for the most current deployment guidance and requirements.10 stepssite:github.com cluster-toolkit af3-slurm README setup instructions10 resultscluster-toolkit/examples/science/af3-slurm at main · GoogleCloudPlatform/cluster-toolkitgithub.comcluster-toolkit/examples/README.md at main · GoogleCloudPlatform/cluster-toolkitgithub.comcluster-toolkit/community/examples/AMD/README.md at main · GoogleCloudPlatform/cluster-toolkitgithub.comcluster-toolkit/community/modules/compute/schedmd-slurm-gcp-v6-nodeset/README.md at main · GoogleCloudPlatform/cluster-toolkitgithub.comcluster-toolkit/examples at main · GoogleCloudPlatform/cluster-toolkitgithub.comcluster-toolkit/examples/hpc-slurm.yaml at main · GoogleCloudPlatform/cluster-toolkitgithub.comcluster-toolkit/community/examples/hpc-slurm-local-ssd.yaml at main · GoogleCloudPlatform/cluster-toolkitgithub.comcluster-toolkit/examples/cae/README.md at main · GoogleCloudPlatform/cluster-toolkitgithub.comGitHub - colbyford/af3-on-hpc: Logic for running AlphaFold3 on an HPC clustergithub.comdeepops/docs/slurm-cluster/README.md at master · NVIDIA/deepopsgithub.comOrchestrated comprehensive AlphaFold 3 cloud setup guide for bioinformatics expert.Perfect! I now have comprehensive information about setting up AlphaFold 3 at scale on Google Cloud. Let me compile this into a clear, structured guide for the user who has bioinformatics expertise but no cloud experience. I should cover:

Overview of the Google Cloud AlphaFold 3 High-Throughput Solution
Prerequisites and requirements
Architecture components
Step-by-step setup process
Cost considerations
Key concepts they need to understand

Let me structure this in a way that's accessible to someone without cloud experience.Great! I've found comprehensive information about setting up AlphaFold 3 at scale on Google Cloud. Let me walk you through the process step-by-step, translating the cloud concepts into terms you'll understand.
Overview: AlphaFold 3 High-Throughput Solution on Google Cloud
Google has created a specialized high-throughput solution for AlphaFold 3 using their Cluster Toolkit, which enables efficient batch processing of hundreds to tens of thousands of sequences while automatically scaling infrastructure to minimize costs Deven GoratelaGoogle Cloud.
Key Components You Need to Understand
1. Compute Resources (VMs = Virtual Machines)
Think of these as remote computers you rent:

A100 or H100 GPUs: Required for the inference step (structure prediction)
CPU-only nodes: For the data pipeline (database searches)

2. Storage

Cloud Storage Bucket: Like a shared network drive (stores databases, ~1TB)
Persistent Disks: Local storage attached to VMs

3. Job Scheduler (Slurm)
This automatically manages your thousands of jobs - submitting them, allocating resources, and handling queues. You're probably familiar with this concept from HPC environments.
Prerequisites & Requirements
1. Model Access
Request AlphaFold 3 model parameters by completing the form at Google DeepMind. Access is granted at their discretion within 2-3 business days for non-commercial use GitHub.
2. Google Cloud Account Setup

Create a Google Cloud account
Set up a project (this groups all your resources)
Enable billing (you'll get free credits to start)

3. Quota Requirements
For the autoscaling cluster blueprint, you'll need quota for up to 3 c3d-highmem-180 CPUs and up to 10 each of g2-standard-1g, a2-highcpu-1g, and a2-ultragpu-1g GPU VMs when fully scaled GitHub. You'll need to request quota increases through the Google Cloud Console.
4. Technical Requirements
AlphaFold 3 requires Linux, up to 1TB of disk space for genetic databases (SSD recommended), an NVIDIA GPU with Compute Capability 8.0 or greater (A100 or H100), and at least 64GB of RAM GitHub.
Step-by-Step Setup Process
Phase 1: Install Google Cloud Tools (15-30 minutes)

Install the gcloud CLI on your local machine:

bash# Follow instructions at cloud.google.com/sdk/docs/install
curl https://sdk.cloud.google.com | bash
exec -l $SHELL
gcloud init

Clone the Cluster Toolkit:

bashgit clone https://github.com/GoogleCloudPlatform/cluster-toolkit
cd cluster-toolkit
make
./gcluster --version
Phase 2: Configure Your Cluster (1-2 hours)
The Cluster Toolkit provides a blueprint specifically for AlphaFold 3 at examples/science/af3-slurm/ GitHub. This blueprint creates:

Login node: Where you submit jobs
Controller node: Manages the Slurm scheduler
Autoscaling compute partitions:

Datapipeline partition: CPU nodes for database searches
Inference partition: GPU nodes for structure prediction



Key configuration file: af3-slurm.yaml
yamlvars:
  project_id: YOUR_PROJECT_ID  # Your Google Cloud project
  deployment_name: af3-cluster
  region: us-central1  # Choose your region
  zone: us-central1-a
Phase 3: Deploy Infrastructure (30-60 minutes)
bash# Navigate to the AF3 solution directory
cd examples/science/af3-slurm

# Create the deployment
./gcluster create af3-slurm.yaml --vars project_id=YOUR_PROJECT_ID

# Deploy using Terraform (Google's infrastructure-as-code tool)
cd af3-cluster
terraform init
terraform apply  # Type 'yes' when prompted
This creates all the networking, storage, and compute resources automatically.
Phase 4: Bootstrap Databases (~30 minutes)
A Slurm job is provided to populate the database bucket in the correct format. When executed, this operation takes approximately 30 minutes and only needs to be done once GitHub.
bash# SSH into the login node (instructions printed after deployment)
gcloud compute ssh login-node --zone=us-central1-a

# Submit the database bootstrapping job (script is pre-configured)
sbatch bootstrap_databases.sh
Phase 5: Upload Model Weights
bash# Copy your AlphaFold 3 model parameters to Google Cloud Storage
gsutil cp /path/to/your/af3_weights.bin gs://YOUR_BUCKET/weights/
Running Your AlphaFold 3 Jobs
Input Format
AlphaFold 3 uses JSON format for input files, specifying sequences, model seeds, and other parameters GitHub. Example:
json{
  "name": "my_protein",
  "sequences": [
    {
      "protein": {
        "id": ["A"],
        "sequence": "MKFLKFSLLTAVLLSVVFAFSSCGDDDD..."
      }
    }
  ],
  "modelSeeds": [1],
  "dialect": "alphafold3",
  "version": 1
}
Submitting Jobs
The solution provides two launchers: a Simple Job Launcher bash script that takes an AlphaFold 3 JSON file and submits it to the autoscaling Slurm cluster, and a Simple Service Launcher that monitors a GCS bucket for input files GitHub.
Option 1: Individual job submission
bash# Submit a single job
./submit_af3_job.sh input.json

# Submit multiple jobs
for file in inputs/*.json; do
  ./submit_af3_job.sh "$file"
done
Option 2: Service mode (for continuous processing)
Upload JSON files to a designated Google Cloud Storage bucket, and the service automatically processes them.
Key Advantages of This Setup

Autoscaling: The cluster automatically scales infrastructure up and down to minimize costs Deven Goratela
Separation of CPU/GPU work: The data pipeline (CPU-only, time-consuming genetic and template search) can run separately from inference (GPU-required) GitHub, optimizing resource usage
Parallel processing: Run thousands of predictions simultaneously
Pay-per-use: You only pay for compute time actually used

Cost Considerations
Approximate costs (US prices, vary by region):

A100 GPU (80GB): ~$3-4/hour per GPU
CPU nodes: ~$0.50-2/hour per node depending on size
Storage: ~$0.10/GB/month for databases
Preemptible/Spot instances: Up to 91% cheaper but can be interrupted

Cost-saving tips:

Use preemptible VMs for non-urgent work
Shut down the cluster when not in use
Use the smaller a2-highgpu machines for shorter sequences

Monitoring and Management
View your jobs:
bashsqueue  # See queued jobs
sacct   # See completed jobs
sinfo   # See node status
Important Considerations

Data pipeline is I/O intensive: Database searches run against 4 databases in parallel, so optimal CPU core count is cores-per-Jackhmmer × 4 GitHub
GPU memory limits: A single NVIDIA A100 80GB can handle inputs with up to 5,120 tokens; an H100 80GB has similar capacity GitHub
Compilation caching: Use the JAX persistent compilation cache with the --jax_compilation_cache_dir flag to avoid recompiling the model between runs GitHub

Getting Started Checklist

 Request AlphaFold 3 model parameters from Google DeepMind
 Set up Google Cloud account and project
 Install gcloud CLI and Cluster Toolkit
 Request necessary quota increases
 Deploy the cluster using the blueprint
 Bootstrap databases
 Upload model weights
 Test with a single job
 Scale up to batch processing

Additional Resources

Google Cloud documentation: https://cloud.google.com/cluster-toolkit/docs
AlphaFold 3 GitHub: https://github.com/google-deepmind/alphafold3
Cluster Toolkit examples: https://github.com/GoogleCloudPlatform/cluster-toolkit/tree/main/examples

Would you like me to elaborate on any specific part of this process, such as cost estimation for your specific workload, troubleshooting common issues, or alternative deployment strategies?
```

We take the chat to be advisory and fact finding and not a plan which is to be determined in this exercise.

## Tasks

1) We will need to have a dry run at building the compute cloud in a different account. Currently no such account exists.
2) Plan what to do to set up the account
3) Plan what to do to build/configure the cluster
4) Implement the plan
5) Record our plans, steps taken and note changes, to come up with a protocol/tutorial for performing the actual build in the kamounlab account
6) Later we will take knowledge from 1) - 5 into a meeting with the research computing team to build the real thing with our learning and their support. 




