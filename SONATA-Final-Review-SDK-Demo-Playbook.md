# SONATA Final Review SDK Demo Playbook
This pages contains the exact walkthrough of the SDK demo to be shown during the final project review in March 2018.

## Preparations

### Installation

```sh
# install son-cli tools
git clone https://github.com/sonata-nfv/son-cli.git

# clone vcdn pilot
git clone https://github.com/sonata-nfv/son-vcdn-pilot.git
```
### Update/refresh

To reflect last minute changes on the descriptors, always update the vcdn pilot folder.

```sh
git pull --rebase upstream master
```

### Activate `virtualenv`

```sh
source son-cli/venv/bin/activate
```

### Launch GUI Validator

```sh
docker run -d -p 8080:8080 -p 5050:5050 -v /home/sonata/son-vcdn-pilot/projects:/projects --name son-validate-gui sonatanfv/son-validate-gui
```

### Connect to SONATA VPN

```sh
sudo ./vpn.sh 
```

### Add some errors to the descriptors

todo

## Playbook

### Step 1: Open the vCDN project in a editor

```sh
subl son-vcdn-pilot/projects/son-vcdn-genericplacement
subl son-vcdn-pilot/projects/son-vcdn-placementssm
```

### Step 2: Validation
#### Step 2.1: Validate the service(s) using CLI

```sh
# service 1
son-validate --project son-vcdn-pilot/projects/son-vcdn-genericplacement
# service 2
son-validate --project son-vcdn-pilot/projects/son-vcdn-placementssm
```

#### Step 2.2: Validate the service(s) using GUI

* Open Firefox and navigate to `127.0.0.1:8080` or click on *SONATA Validator GUI* shortcut.
* Click: *New Validation*
* Check: *Syntax*, *Integrity*, and *Topology*
* Set path: `/projects/son-vcdn-genericplacement` or `/projects/son-vcdn-placementssm`
* Click: *Validate*

#### Step 2.3: Fix the error(s) found during validation

TODO

#### Step 2.4: Validate the service(s) using CLI (again)

```sh
# service 1
son-validate --project son-vcdn-pilot/projects/son-vcdn-genericplacement
# service 2
son-validate --project son-vcdn-pilot/projects/son-vcdn-placementssm
```

### Step 3: Package the service(s)

```sh
# package 1
son-package --project son-vcdn-pilot/projects/son-vcdn-genericplacement

# package 2
son-package --project son-vcdn-pilot/projects/son-vcdn-placementssm
```

### Step 4: On-board the service(s)

#### Step 4.1: Authentication
Log into the remote service platform.
```sh
son-access auth -u sonata -p 1234
```

#### Step 4.2: Package upload
Upload the packages:
```sh
son-access push --upload eu.sonata-nfv.son-vcdn-genericplacement.0.1.son
son-access push --upload eu.sonata-nfv.son-vcdn-placementssm.0.1.son 
```

## Videos

TBD

## Pre-installed virtual machine

* Cannot be made public due to credentials contained in the VM.
* Ask: Manuel Peuster (manuel . peuster @ upb . de)


## Other references

TBD

## Optional

### SONATA Editor

```sh
cd son-editor-backend
docker-compose up
```

Browse: `http://localhost`