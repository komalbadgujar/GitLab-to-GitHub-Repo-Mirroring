# 🔁 GitLab to GitHub Repo Mirroring

## Introduction
In the development world, repositories are treasures that we have because we keep all of our works in there. However, sometimes we need to use more than one repository and there might be a requirement that synchronizing two repositories.
 In this story, I will show you how to mirroring your GitLab Repository to GitHub Repository . The step is very simple. Please read all the step below. Thanks …

### What Is Mirroring?
Mirroring is the process of creating an exact copy of a repository. Unlike a simple fork, a mirror includes all branches, tags, commits, and histories of the original repository. You can use this approach when you want a copy of a project in your account but also want it to stay in sync with the original over time.


## 📌 Objective
To set up a mirror repository so that any updates pushed to GitLab automatically reflect in GitHub.

## 🛠️ Tools Used
- GitLab

    GitLab is a web-based DevOps platform that provides a complete CI/CD toolchain for software development, all in a single application. It is widely used for source code management (SCM) using Git and includes powerful features for collaboration, automation, and deployment.

- GitHub

    GitHub is a cloud-based platform for version control and collaboration, built around Git, the popular distributed version control system. It allows developers to store, manage, track, and collaborate on code for any project, from open source to enterprise software.

- Git (CLI)

    Git is a distributed version control system that helps developers track changes in source code, collaborate with others, and manage different versions of their code efficiently.

- Personal Access Tokens (PAT)

    A Personal Access Token (PAT) is a secure alternative to using your password for authenticating with Git services like GitHub or GitLab, especially when using the command line or automation tools.

## Steps to Mirror GitLab to GitHub

### Step 1 : Craete Repository on Github
First open Your GitHub account on browser
- Right side corner --> click on (+) --> New Repository 
- Configure section
    - Repository name - Gitlab-Repo-Mirroring
    - choose --> public
    - Initialize this repository with: check in the box
    - click on --> create repository

![project screenshot](/Images/CreatingonGithub.png)

Here your Github repo is created

![project screenshot](/Images/githubrepo.PNG)

## Step 2 : Create Token(classic) On GitHub

We have to create a token for PAT acts like a password substitute for HTTPS authentication to allow GitLab to push changes to GitHub.

- Click on Your Profile
- Click on Setting --> Scroll down --> see last option 
- Select Developer setting 
- Left-side-corner --> click on **"Persnol access token"**
- From that select --> Tokens(classic).
- Righ-side --> click on **"Generate new token"** 
- Select from drop down list --> **"Generate new token(classic)"**
- Note --> Mirroring Gitlab To GitHub
- Select scopes --> check in all boxes.
- Generate Token

After That You have to copy the Token and Paste somewhere safely. Bcz it's a one time pop-up.

we need that token in GitLab Configuration. 

![project screenshot](/Images/token.PNG)

### Step 3 : Craete project on GitLab.

![project screenshot](/Images/gitlabdashboard.PNG)

Here you can see on top-right-corner
- click on New Project
- select --> create blank project
- Project name --> GitHub-Repo-Mirroring
- Project URL --> click on drop-down menu --> select users
- Visibility Level --> public
- Project Configuration --> Initialize repository with a 
                                    README
- click on **"create project"**

Here is the sample configuration of GitLab Repo.

![project screenshot](/Images/Gitlabrepo.PNG)

Here is your GitLab Repo

![project screenshot](/Images/aftergitlab.PNG)

### Step 4 : Set up mirroring in GitLab

![project screenshot](/Images/repo-dashboard.png)

Now In above image im speciafied how's the steps are going in flow 
- First click on left-side-corner marked symbol
- Then click on Project
- After that click on created project name 

![project screenshot](/Images/configure.png)
 
Now you can click on mention section in above image step-by-step

![project screenshot](/Images/mirroring.png)

- First click on **"Mirroring repositories"**.
- Then click on **"Add New"**.

![project screenshot](/Images/mirroring-configure.png)

You Can above image to have to do some setup for Repo-Mirroring

- In first section you have to give URL(path of GitHub Repo)
    - Go to GitHub
    - Click on created repo
    - click on Code
    - Copy the HTTPS(URL).
    
![project screenshot](/Images/copy-URL.png) 

- In second section give **"GitHub User Name"**
- 3rd section give **"Token"** . copy and paste here token 
- Mirror Repository.

Here is your Repo-Mirroring created.

### Step 5 : Test the mirroring
- Clone your gitlab repository on your local machine 
- create one file 
- git add . (add the file)
- git commit -m "msg" (commit )
- git push (push the action on remote repo)
- Now check on Github automatically that file present in    your github repository.
 

## Overview
This project demonstrates how to mirror a GitLab repository to GitHub, enabling seamless synchronization of code between both platforms. By setting up push mirroring in GitLab, every commit or change made to the GitLab repo is automatically pushed to GitHub. This setup is ideal for backups, cross-platform visibility. 




