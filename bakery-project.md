# Fatou's Bakery — Linux & Git Project

## Project setup

### 1. Creating the Ubuntu virtual machine

I installed Multipass on my Mac and created a new Ubuntu virtual machine called `bakery`.

I use this virtual machine as my Linux environment for the Fatou's Bakery project.

- VM name: bakery
- Operating system: Ubuntu 26.04 LTS
- Username: ubuntu
- Git version: 2.53.0

I connected to the VM using:

`multipass shell bakery`

### 2. Setting up SSH authentication

I needed to connect my Ubuntu VM to GitHub using SSH.

SSH stands for Secure Shell. It allows secure communication between computers and services.

I generated an SSH key pair using:

`ssh-keygen -t ed25519 -C "my-email"`

I learned that:
- A private key must stay private and must never be shared.
- A public key can be shared with services such as GitHub.
- The two keys work together to authenticate the connection.

I added my public SSH key to GitHub:

GitHub → Settings → SSH and GPG keys → New SSH key.

I used the title `bakery VM` and selected `Authentication Key`.

I tested the connection using:

`ssh -T git@github.com`

GitHub confirmed the connection:

`Hi Filip0504! You've successfully authenticated, but GitHub does not provide shell access.`

This means the SSH authentication worked successfully.

### 3. Creating the GitHub repository

I created a new GitHub repository called:

`fatous-bakery`

I then copied its SSH address and cloned the repository inside my Ubuntu VM.

Command used:

`git clone git@github.com:Filip0504/fatous-bakery.git`

Git created a local copy of the repository inside my VM.

Terminal displayed:

`Cloning into 'fatous-bakery'...`

It also showed a warning that the repository was empty. This was expected because I had just created the repository and had not added any files yet.

### 4. Understanding the repository

I used these commands to navigate and inspect the project:

- `pwd` — shows my current working directory.
- `ls` — lists files and directories.
- `cd fatous-bakery` — enters the project directory.
- `ls -la` — shows all files, including hidden ones.

I learned that Git creates a hidden directory called `.git`.

This directory contains Git's internal information, including repository history and configuration.

I also learned:
- `.` means the current directory.
- `..` means the parent directory.
- `~` represents my home directory.

### 5. Understanding Git

Git is a version control system.

It helps me track changes in my project and return to an earlier version if something goes wrong.

GitHub is an online service where I can store and share my Git repositories.

I also learned the difference between:
- `git add` — prepares changes for a commit.
- `git commit` — saves changes in the local Git history.
- `git push` — sends committed changes to GitHub.

### 6. Understanding branches

A branch is a separate line of work inside a Git repository.

It allows me to work on a ticket without making unfinished changes directly on the main branch.

The workflow is:

One ticket = one branch = one pull request.

For Ticket 1, I created a new branch using:

`git checkout -b ticket-1-teams`

I learned:
- `git` runs the Git tool.
- `checkout` switches branches.
- `-b` creates a new branch and switches to it.
- `ticket-1-teams` is the branch name.

Terminal confirmed:

`Switched to a new branch 'ticket-1-teams'`

I am now working on the Ticket 1 branch.

---

## Ticket 1 — Create team groups

### Goal

Create four Linux groups for the bakery employees.

The groups will make it easier to organise employees into teams and manage their access.

### 1. Groups created

- `production` — Production team
- `ventes` — Sales team
- `compta` — Accounting team
- `boulangerie` — Shared bakery group

### 2. Commands used

I created the four groups using:

`sudo groupadd production`

`sudo groupadd ventes`

`sudo groupadd compta`

`sudo groupadd boulangerie`

I learned that:

- `sudo` gives a command elevated privileges.
- `groupadd` is the Linux command for creating a group.
- The final word is the name of the group.

### 3. Verifying the groups

I used:

`getent group production ventes compta boulangerie`

Terminal returned:

production:x:1001:

ventes:x:1002:

compta:x:1003:

boulangerie:x:1004:

This confirmed that all four groups were created successfully.

I learned that GID stands for Group ID. Linux uses a numerical identifier to identify each group.

The groups currently have no supplementary members because I haven't created or added the employees yet.

### 4. What I learned

I learned that Linux groups make it easier to organise users into teams and manage their access.

Instead of managing every user individually, we can put users into groups.

I also learned that every group has its own GID (Group ID), which Linux uses to identify it.

Ubuntu documentation showed `addgroup` and `delgroup`.

The `man` command opens a manual page for a Linux command.

The `-g` / `--gid` option lets an administrator specify a Group ID instead of accepting an automatically assigned one.

I practised using `sudo`, `groupadd` and `getent` to create and verify Linux groups.




## Ticket 2 – Create users and add them to groups

Created four user accounts:
- fatou
- moussa
- awa
- ibrahim

Commands used:
- `sudo adduser fatou`
- `sudo adduser moussa`
- `sudo adduser awa`
- `sudo adduser ibrahim`

Added the users to their working groups:

- `sudo usermod -aG production,boulangerie moussa`
- `sudo usermod -aG ventes,boulangerie awa`
- `sudo usermod -aG compta,boulangerie ibrahim`
- `sudo usermod -aG production,ventes,compta,boulangerie fatou`

Verified the accounts and group memberships with `id username`.

What I learned:
- Every user gets their own primary group when the account is created.
- Supplementary groups allow users to access shared resources based on their job.
- `-G` specifies supplementary groups.
- `-a` means append. It is important because without it, existing supplementary group memberships can be replaced.



### Ticket 3 – Protect the folders

Commands I used:

```bash
sudo mkdir -p /srv/boulangerie/{recettes,commandes,compta,commun}

sudo chown root:production /srv/boulangerie/recettes
sudo chown root:ventes /srv/boulangerie/commandes
sudo chown root:compta /srv/boulangerie/compta
sudo chown root:boulangerie /srv/boulangerie/commun

sudo chmod 2770 /srv/boulangerie/{recettes,commandes,compta,commun}

ls -l /srv/boulangerie
```

What I learned:

I created four folders for the different teams in the bakery.

I used `chown` to assign the correct group to each folder. The owner stays root, while the team gets access through its group.

I learned that Linux permissions have three categories: owner, group and others.

- `4` = read
- `2` = write
- `1` = execute
- `7` = read, write and execute
- `0` = no permissions

The `2770` permission gives the owner and group full access, while others have no access.

The extra `2` enables setgid. New files and folders inherit the group of their parent folder. This helps the team share files without manually changing the group every time.

I checked the result with `ls -l`. All four folders showed `drwxrws---` and the correct groups.



## Ticket 4 – Work begins

I logged in as the different employees to test if they could work with the folders assigned to their teams.

I used `su - username` to switch between accounts and `exit` to return to my ubuntu account.

### Files created

**Moussa:**

```bash
echo "Flour, water, salt, yeast" > /srv/boulangerie/recettes/baguette.txt
```

**Ibrahim:**

```bash
echo "October revenue: 12,000 euros" > /srv/boulangerie/compta/report.txt
```

**Awa:**

```bash
echo "Order: 50 croissants for Saturday" > /srv/boulangerie/commandes/saturday.txt

echo "Schedule: I work Saturday morning" > /srv/boulangerie/commun/schedule.txt
```

I checked the files with `ls -l` to see if they were created and who owned them.

### What I learned

- `su -` allows me to switch to another user.
- `exit` takes me back to the previous user.
- `echo` writes text.
- `>` sends the text into a file. If the file already exists, it will be overwritten.
- `ls -l` shows details about files, including owner, group and permissions.

I noticed that the group of a new file depends on the group of its parent folder.

For example, Awa created two files, but they have different groups:

- `saturday.txt` belongs to `ventes`.
- `schedule.txt` belongs to `boulangerie`.

This showed me that the setgid permission from Ticket 3 works as expected.



## Ticket 5 – Access audit

I tested if the employees could access files based on their group memberships and folder permissions.

### 1. Testing access

**Awa – Accounting report**

```bash
su - awa
cat /srv/boulangerie/compta/report.txt
```

Result: Permission denied.

Awa could not read the accounting report because she is not a member of the `compta` group.

**Moussa – Customer orders**

```bash
su - moussa
ls /srv/boulangerie/commandes
```

Result: Permission denied.

Moussa could not access the orders folder because he is not a member of the `ventes` group.

**Fatou – Accounting report**

```bash
su - fatou
cat /srv/boulangerie/compta/report.txt
```

Result: The text was displayed successfully.

Fatou could read the report because she belongs to all the bakery teams.

**Moussa – Shared schedule**

```bash
su - moussa
echo "Moussa: Sunday" >> /srv/boulangerie/commun/schedule.txt
```

Result: The text was added successfully.

Moussa could write to the shared schedule because he is a member of the `boulangerie` group.

### 2. What I learned

- `cat` displays the contents of a file.
- `ls` lists the contents of a directory.
- `>>` appends text to an existing file without deleting the previous content.
- Group membership and folder permissions determine which files and folders a user can access.

I learned that employees should only have access to the files they need for their work. This is called the principle of least privilege.



## Ticket 6 — Role change

Moussa changed roles from production to sales. I removed him from the `production` group and added him to the `ventes` group.

Commands used:
- `sudo gpasswd -d moussa production`
- `sudo usermod -aG ventes moussa`

I logged in again as Moussa to test the permissions.

Results:
- Moussa could no longer access `/srv/boulangerie/recettes`.
- Moussa could access `/srv/boulangerie/commandes` and see `saturday.txt`.

I learned that when an employee changes roles, it is important to remove them from the old group before adding them to the new group. This prevents them from keeping access to files they no longer need.




## Ticket 7 — Who has admin rights?

I checked who belongs to the sudo group and verified Awa's sudo permissions.

Commands used:
- `getent group sudo`
- `sudo -l -U awa`

Results:
- The `ubuntu` account belongs to the `sudo` group.
- Awa is not allowed to use sudo.

I learned that administrator rights should only be given to people who need them. Giving everyone admin access increases the risk of accidental damage or unauthorized changes.




## Ticket 8 — Awa is leaving (offboarding)

Awa left the company, so I had to remove her access without losing her work.

First, I locked her account and searched for files owned by her.

Commands used:
- `sudo usermod -L awa`
- `sudo find /srv/boulangerie -user awa`

I found two files:
- `/srv/boulangerie/commun/schedule.txt`
- `/srv/boulangerie/commandes/saturday.txt`

I transferred ownership of both files to Fatou.

I then created a backup of Awa's home directory:
- `sudo mkdir -p /srv/archives`
- `sudo tar -czf /srv/archives/awa-home.tar.gz /home/awa`

I checked that the archive existed and inspected its contents before deleting her account.

Finally, I deleted Awa's account and home directory:
- `sudo deluser --remove-home awa`

Results:
- Awa's account no longer exists.
- Both work files belong to Fatou.
- The backup is preserved in `/srv/archives/awa-home.tar.gz`.
- No files with missing owners were found under `/srv`.

I learned that offboarding must be done in the correct order. First lock the account, then transfer and back up the work, verify everything, and only then delete the account.




## Ticket 9 — Final report

### 1. Access matrix

I checked the access rights for all employees.

- Fatou has access to all four folders.
- Moussa has access to commandes and commun after changing to sales.
- Ibrahim has access to compta and commun.
- Awa had access to commandes and commun before leaving the company.

### 2. Access audit results

During Ticket 5, I tested whether employees could access files outside their assigned teams.

Awa could not access the accounting report.

Moussa could not access customer orders.

Fatou could access the accounting report.

Moussa could write to the shared schedule.

All tests produced the expected results.

### 3. Three things I learned

Linux groups make it easier to manage users and their access to shared resources.

File permissions and the principle of least privilege help protect sensitive information.

Git branches and pull requests allow me to work on individual tasks, track changes and merge them safely into the main branch.

### Final reflection

During this project, I practised managing Linux users and groups, setting folder permissions, testing access, changing user roles and handling employee offboarding.

I also practised using Git and GitHub to document my work and manage changes through branches and pull requests.
