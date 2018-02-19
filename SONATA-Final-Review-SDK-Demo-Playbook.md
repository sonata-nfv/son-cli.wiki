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
# TODO mount local projects as volume
docker run -d -p 8080:8080 -p 5050:5050 --name son-validate-gui sonatanfv/son-validate-gui
```

## Playbook

### Step 1: Foo bar

### Step 2: Foo bar

### Step X: Validate the service(s)

```sh
# service 1
son-validate --project son-vcdn-pilot/projects/son-vcdn-genericplacement
# service 2
son-validate --project son-vcdn-pilot/projects/son-vcdn-placementssm
```

### Step X: Package the service(s)

```sh
# package 1
son-package --project son-vcdn-pilot/projects/son-vcdn-genericplacement

# package 2
son-package --project son-vcdn-pilot/projects/son-vcdn-placementssm
```

### Step X: On-board the service(s)

## Videos

TBD

## Pre-installed virtual machine

## Other references

TBD