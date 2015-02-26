Step 1. Go to raxio_jobs_data_public_upstream_merge job and update PrivateRepo with https://github.com/dimtruck/OpenStackProject.git

Step 2. Add your public key you generated to your user and also set up git config
   78  git config --local user.name "dimtruck"
   79  git config --local user.email "dimalg@gmail.com"

Add rax.py to path
Add .profile 

Add your key to your private clone in Github

Add key to ssh/config

````
Host github.com
  HostName github.com
  User git
  IdentityFile /var/lib/jenkins/.ssh/id_rsa
  StrictHostKeyChecking no
  UserKnownHostsFile=/dev/null
````

### Overall

raxpub
source .profile as jenkins user 'cause jenkins can't find ansible

sonar has to point to port 9000 because internally that's where it lives...externally it's on 8001 

### Downstream:

Have to update 
GitHub Plugin
Token Macro Plugin	 
Git Plugin	 
GitHub API Plugin	 

-- have to add your token


-- just for testing install ngrok.
-- make sure that you don't have .git at the end of the pr stuff 

### Upstream:

Add jenkins and own user ssh key to gerrit
restart the jenkins server!
