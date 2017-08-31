The son-workspace tool plays two major roles, the creation and management of a development workspace/environment and the creation of projects. A workspace contains a user-specific configuration which can be used for the creation and maintenance of multiple projects.

# Workflow

The current usage of the tools follows a simple workflow that start with the creation of a workspace. In order to do that, the developer should invoke the son-workspace tool with the --init option. This creates a new workspace. The developer should then check the created files and edit them where needed, as the workspace contains personal information. The next step is the creation of a project. In order to do so the developer should invoke the son-workspace tool with the --project option. The new project can be committed to source control and shared with other developers. A basic workspace workflow is shown in fig:son-workspace-tool.

<uml>
title son-workspace tool#fig:son-workspace-tool
@startuml

left to right direction

package "son-workspace" {
 agent "Initialize\nworkspace" as init_workspace
 agent "Configure\nworkspace" as config_workspace
 agent "Create\nprojects" as create_projects
 agent "Project #1" as prj1
 agent "Project #2" as prj2
 agent "Project #3" as prj3
 agent "..." as prjn 
}

# Usage

This tool is responsible to create workspaces and generate project layouts.

```sh
usage: son-workspace [-h] [--init] [--workspace WORKSPACE] [--project PROJECT]
                     [--debug]

Generate new sonata workspaces and project layouts

optional arguments:
  -h, --help            show this help message and exit
  
  --init                Create a new sonata workspace
  
  --workspace WORKSPACE
                        location of existing (or new) workspace. If not
                        specified will assume '$HOME/.son-workspace'
                        
  --project PROJECT     create a new project at the specified location
  
  --debug               increases logging level to debug
```

Example on how to create an workspace and a project:

```sh
	son-workspace --init --workspace /home/user/workspaces/ws1
	son-workspace --workspace /home/user/workspace/ws1 --project /home/user/workspace/ws1/projects/p1
```

This example creates the workspace 'ws1' and a project 'p1' associated with it.

