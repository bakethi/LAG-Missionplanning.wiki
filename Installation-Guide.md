This is the installation of the base LAG Repo. This will be updates as our Project grows. 

Standard installation procedure on Ubuntu Systems:

# Setting Up the Project on Ubuntu

## 1. Clone the Repository
First, pull the latest code from the GitHub repository:

```bash
git clone https://github.com/bakethi/LAG-Missionplanning.git
cd LAG-Missionplanning
```

## 2. Set Up a Virtual Environment
Create a Python virtual environment named `.venv`:

```bash
python3 -m venv .venv
```

## 3. Activate the Virtual Environment
Activate the virtual environment:

```bash
source .venv/bin/activate
```

Once activated, you should see `(.venv)` at the beginning of your terminal prompt.

## 4. Install Dependencies
Install the required packages from `requirements.txt`:

```bash
pip install -r requirements.txt
```

## 5. Verify Installation
You can check installed dependencies using:

```bash
pip list
```

Your environment is now set up and ready to use!

## 6. Run train_heading.sh

```bash
bash scripts/train_heading.sh
```

[Original LAG Readme](https://github.com/liuqh16/LAG/blob/master/README.md)