_Under development_

This guide has been created to support standardizing the [AzOps](https://github.com/Azure/AzOps) release process, ensuring consistency across all new releases.

### Draft the release notes

The first part of the release process is to draft the release notes, these will be used as a change log and provide updates to the communities.

Release notes are organized with the following topic areas:

* Features
* Enhancements
* Bugs
* Documentation

The topic areas above align with the repository labels which are assigned to all pull requests. This provides simple grouping of pull requests and easies the process of drafting the release notes.

When a pull request is opened within the repository, it will also be assigned a milestone (Ex: Release - v0.5). This milestone can be used to filer all pull requests that are part of the new release.

Review each pull request description & code to summarize the change and add it to the relevant topic within the release notes.

A list of milestones can be found [here](https://github.com/Azure/AzOps/milestones) and previous release notes can be found [here](https://github.com/Azure/AzOps/releases)

> At the time of writing this guide the release notes creation is not yet automated.

### Close the milestone

The next stage is the close the current milestone, navigate to the [Milestones](https://github.com/Azure/AzOps/milestones).

If there are any open Pull Requests assigned to the milestone, please move them to the next milestone before closing the current milestone.

### Update project board

Within the repository we use a number of methods for tracking changes, after a pull request is merged it will be added and moved to the *Pending release* column on the project board.

As part of the release process, all the items within the *Pending release* column will need to be moved to *Done*.

The project board can be found [here](https://github.com/Azure/AzOps/projects/1)

### Create the release branch

The next step is to create a new branch. Within the repository, the branches are organized into three types (default / features / releases).

The branches are configured with branch protection, this will block the GitHub Actions from successfully running when the new branch is created and will need to be temporarily disabled.

To create the branch, switch to the default branch (main) from that create the branch with the following naming standard - 'release/v0.*'. 

You can also navigate to [Branches](https://github.com/Azure/AzOps/branches) to view previous releases.

### Verify the version updates

When the branch is created it will trigger a GitHub Actions workflow, this automation handles the updating of versioning within the source code and image tags in preparation for release.

The actions workflow will make the following modifications to the branch:

* Extract branch name & version
* Extract container name
* Update Templates (template.json)
* Update Action Manifest (action.yml)
* Update Module Manifest (AzOps.psd1)
* Create commit
* Push changes to branch

After the workflow completes, the release branch will display 1 commit ahead of the default branch (main).

The workflow status can be found [here](https://github.com/azure/azops/actions?query=workflow%3A%22Create+new+branch%22)

> Branch policies will need to be temporarily removed during the release process to allow the workflow to commit changes.

### Create the release

The next stage in the process is to create the release along with the tag, this takes place within the [Releases](https://github.com/Azure/AzOps/releases) area.

Navigate to the 'draft a new release' and provide the following details:

Publish this Action to the GitHub Marketplace: *Unticked*
Tag version: 0.*
Target: *New release branch*
Release title: v0.*
Description: *Add the new release notes*
This is a pre-release: *Ticked*

You are now ready to *Publish release*

### Verify the image creation

Final step of the process is to validate that the release workflow has completed successfully. After the release tag has been created another action will be triggered.

The action workflow will runs the following steps:

* Extract branch name & version
* Build Docker image
* Tag Docker image with version
* Push Docker image to Docker Hub

Workflow status be found [here](https://github.com/azure/azops/actions?query=workflow%3A%22Build+container+image%22)

AzOps Docker images can be located on [Docker Hub](https://hub.docker.com/)
