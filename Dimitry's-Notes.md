Step 1. Go to raxio_jobs_data_public_upstream_merge job and update PrivateRepo with your private repository!

Step 2. Add your public key you generated to your user and also set up git config

Example:

````
   78  git config --local user.name "dimtruck"
   79  git config --local user.email "dimalg@gmail.com"
````

Add .profile to jenkins user (can just copy from /home/vagrant/.profile)

Add your ssh key to your private clone in Github

Update .ssh/config for jenkins user

````
Host github.com
  HostName github.com
  User git
  IdentityFile /var/lib/jenkins/.ssh/id_rsa
  StrictHostKeyChecking no
  UserKnownHostsFile=/dev/null
````

### Overall

Create .raxpub as jenkins user in /var/lib/jenkins.  That should have all public cloud information
source .profile as jenkins user for jenkins can't find ansible

sonar has to point to port 9000 because internally that's where it lives...externally it's on 8001 

### Downstream:

Have to update manually in Jenkins:

- GitHub Plugin
- Token Macro Plugin	 
- Git Plugin	 
- GitHub API Plugin	 

have to add your access token to Github Pull Request Builder section in jenkins system configuration

just for testing install ngrok, start it, and copy it to Published Jenkins URL field in jenkins system configuration under Github Pull Request Builder.  Also, copy it into Jenkins URL under Jenkins location or else your reverse proxy will be broken.

make sure that you don't have .git at the end of the pr stuff  (???)

### Upstream:

Add jenkins and own user ssh key to gerrit
restart the jenkins server!

### Deployments:

add export GITHUB_TOKEN=<your github token> to .profile
comment out test so that the deployment passes
