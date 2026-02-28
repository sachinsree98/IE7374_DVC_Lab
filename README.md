# DVC Lab - Data Version Control with Google Cloud Storage

This project demonstrates data versioning using [DVC](https://dvc.org/) with Google Cloud Storage (GCS) as the remote backend.

## Prerequisites

- Python 3.8+
- Git
- Google Cloud Platform account with a GCS bucket created
- GCP Service Account key (JSON) with **Storage Admin** permissions

## Setup Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/sachinsree98/IE7374_DVC_Lab.git
cd IE7374_DVC_Lab
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure DVC Remote Credentials

Set your GCP service account key path:

```bash
dvc remote modify myremote credentialpath "/absolute/path/to/your-service-account-key.json"
```

### 4. Pull Data from Remote

```bash
dvc pull
```

This will download the tracked dataset from GCS into the `data/` folder.

## Usage

### Pushing Data Changes

```bash
dvc add data/
git add data.dvc .gitignore
git commit -m "Update dataset"
dvc push
```

### Switching Between Data Versions

```bash
git log --oneline                        # Find desired commit
git checkout <commit-hash> -- data.dvc   # Checkout that version's metadata
dvc checkout                             # Sync actual data to match
```

## Project Structure

```
├── .dvc/
│   └── config          # DVC remote configuration
├── data/               # Dataset (tracked by DVC, ignored by Git)
├── data.dvc            # DVC metadata file (tracked by Git)
├── .gitignore
├── requirements.txt
└── README.md
```