=== Stable Series (Version 2.0) ===

Use this version for new projects.

Developer libraries:
{{{
sudo add-apt-repository ppa:goby-dev/ppa
sudo apt-get update
sudo apt-get install libgoby2-dev libgoby2
}}}

Optional applications (goby_liaison, etc.)

{{{
sudo apt-get install goby2-apps
}}}

Optional [[http://www.robots.ox.ac.uk/~mobile/MOOS/wiki/pmwiki.php|MOOS]] Applications (pAcommsHandler, etc)

{{{
sudo apt-get install goby2-moos
}}}

Optional unit tests:

{{{
sudo apt-get install goby2-test
}}}


=== Old Stable Series (Version 1.1) ===

==== Using the package manager (recommended) ====

If you are using Ubuntu older than 10.04, please see InstallFromSource.

Developer libraries:
{{{
sudo add-apt-repository ppa:goby-dev/ppa
sudo apt-get update
sudo apt-get install libgoby1-dev libgoby1
}}}

Optional [[http://www.robots.ox.ac.uk/~mobile/MOOS/wiki/pmwiki.php|MOOS]] Applications (pAcommsHandler, etc)

{{{
sudo apt-get install goby1-moos
}}}

For a full listing of available packages, see https://launchpad.net/~goby-dev/+archive/ppa

=== Install from source ===

For other ways to access Goby (via version control software, from source, etc.) see InstallFromSource
