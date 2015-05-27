* created keypair
* added public key to github account
* updated `.ssh/config` with block specific to resoundlabs
```
#resoundlabs account
Host github.com-resoundlabs
    HostName github.com
    User git
    IdentityFile ~/.ssh/resoundlabs_github
```
* updated local cloned repo from instructions [here](http://knitatoms.net/2013/10/automatically-use-correct-ssh-key-for-remote-git-repo/)
* specifically... the following are key
```
git config user.name "resoundlabs"
git config user.email "ggolly@gmail.com"
```
* also, since I didn't associate with user when I did the original pull, I had to update with the following...
```
git remote set-url origin git@github.com-resoundlabs:resoundlabs/resoundlabs.github.io.
```
* `gitup`

