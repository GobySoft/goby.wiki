=== General setup ===

I'm using Ubuntu 12.04. Newer versions of Ubuntu should work fine as well. Older versions of {{{pbuilder}}} and the {{{ubuntu-dev-tools}}} may not have the same functionality, so make sure you're using a fairly new version of all of these. You can usually safely install {{{ubuntu-dev-tools}}} for a newer distribution (e.g. 12.10) onto 12.04.

Grab the config files and hooks posted here:
{{{
bzr branch lp:~tes/junk/deb ~/deb
}}}

I'm assuming you have the {{{deb}}} folder in {{{$HOME}}} ({{{~}}}). If you put it elsewhere, it's up to you to change all the configuration files and scripts appropriately.


Add to your environmental variables (e.g. .bashrc):
{{{
export PBUILDFOLDER=$HOME/deb/pbuilder
}}}

Link configuration files to the relevant versions in the repository:
{{{
cd /etc
rm pbuilderrc
ln -s $HOME/deb/dot/pbuilderrc .
cd ~/
ln -s $HOME/deb/dot/.mini-dinstall.conf .
ln -s $HOME/deb/dot/.dput.cf .
}}}
