# Git initial setup and clone.

## Initial setup phase.

 1. Enusure you have an id_rsa and id_rsa.pub in your user directory: ~/.ssh/  (ex: `C:\Users\jgriffin\.ssh` or `C:\cygwin64\home\jgriffin\.ssh`) It should be there for vagrant to be working.
 2. Download PuTTyGen because we need a putty style ppk for tortoise git to work.
        download url:http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html

        direct: https://the.earth.li/~sgtatham/putty/latest/x86/puttygen.exe

 3. Run PuTTyGen: select menu Conversions-> Import Key.
 4. Navigate to the id_rsa file (not .pub) and select that.
 5. Click Open.
 6. Stuff should populate.
 7. Click Save Private Key (click yes we aren't using a passphrase).
 8. Enter the name id_rsa.ppk  (it should still be in your ~/.ssh/ directory if not navigate there)
 9. Click Save.

You can leave this screen up as you will need to copy the entirety of the "Public Key for pasting into OpenSSH authorized_keys file" in a minute.


## GitLab user setup:

 1. Goto: http://192.168.8.5/
 2. Sign in with your corp login, just your login name no /CORP/ or @igcsoftware.com.
 3. Click to profile settings top right icon drop down "Profile Settings" (http://192.168.8.5/profile)
 4. On the top row click "SSH Keys" (http://192.168.8.5/profile/keys)
 5. In the Keys box paste the entirety of your id_rsa.pub (from that puttyGen screen is fine).
 6. Enter a sensible name like "Primary Windows machine" or whatever.
 7. Click Add Key.
 8. If this is the first time you are signing in then, you will need to have an admin add you to the CRM Group as a "Developer".

## GitLab Setup (*OPTIONAL, THOUGH RECOMMENDED*):

  You can, also, setup your vagrant to connect to git as well with its key.
  1. So, ssh into your vagrant.
  2. See if you have an ssh key by listing the file with the command:

      `vagrant@vagrant:~$ ls -la ~/.ssh/id_rsa.pub`

      If it exists move to step 4 OR step 6, otherwise proceed.
  3. Generate a ssh key for your vagrant:

    `vagrant@vagrant:~$ ssh-keygen`

      and hitting enter for all the defaults
  4. Copy the contents of ~/.ssh/id_rsa.pub by:

    `vagrant@vagrant:~$ cat ~/.ssh/id_rsa.pub`

    this will print the key contents to the screen.

  5. Highlight the key contents from the screen and it should automatically "copy" from your terminal, most do atleast.

  6. If you have a private key (id_rsa) but not a public one, run the following command to generate only the public key without generating a new private key

    `vagrant@vagrant:~$ ssh-keygen -y -f ~/.ssh/id_rsa > ~/.ssh/id_rsa.pub`

  7. Back in your GitLab Profiles add another SSH Key for your vagrant machine, enter the pub at top give it a name and click Add Key.

## And now, back on your computer.

### Git client software:

  1. I'm suggesting TortoiseGit, for sake of similarity to tortoiseSVN, we'll revisit this as we get better.
     https://tortoisegit.org/download/
     Apparently, you need: git for windows which can be found here: https://git-scm.com/download/win
  2. I've been trying GitKraken, it does not clone well, and it seems to crash opening our repo or switching branches, works OK the second time.
      https://www.gitkraken.com/
  3. Alternatively, you can use console commands, through gitbash in windows or whatever, and inside your vagrant you can just use git.
  4. I tried sourcetree, and was ultimately displeased with it's graphical and list presentation.
  5. I am going to try out Tower, but it'll be 80$ and it's just into beta on Windows, so it's unlikely we'll use it.

## Usages:
To use gitkraken to clone you should click clone, enter the clone URL as the pull URL
    `ssh://git@192.168.8.5/CRM/test14.git`
and it should work, in reality it crashes, so clone the directory however and then use Open to go into it.

Using gitTortoise to clone, right click in your base directory.  click Clone, enter the clone url
`ssh://git@192.168.8.5/CRM/test14.git`
ensure your directory is good, select "Load Putty Key" enter the path to the PPK you built earlier.  And it should clone.  This works more or
less like tortoiseSVN, you use clone to checkout and commit to commit.  There are more things like pull, that updates your branch, and push to send
your commits to the repository.  Some training obviously will need to be done here.


## NOTES:
Try it out, test14 is a demo, once we're ready, we'll rebase from svn and move on to the real repo.  Which, i'm just leaving out so there's no confusion.
