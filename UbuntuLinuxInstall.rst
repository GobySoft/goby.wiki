=== Stable Series ===

==== Using the package manager (recommended) ====

If you are using Ubuntu older than 10.04, please see InstallFromSource.

Developer libraries:
{{{
sudo add-apt-repository ppa:goby-dev/ppa
sudo apt-get update
sudo apt-get install libgoby1-dev
}}}

Optional [[http://www.robots.ox.ac.uk/~mobile/MOOS/wiki/pmwiki.php|MOOS]] Applications (pAcommsHandler, etc)

{{{
sudo apt-get install goby1-moos
}}}

For a full listing of available packages, see https://launchpad.net/~goby-dev/+archive/ppa

=== Beta Series ===

Developer libraries:
{{{
sudo add-apt-repository ppa:goby-dev/ppa
sudo apt-get update
sudo apt-get install libgoby2-dev
}}}

MOOS modules are not yet available for Goby 2.

=== Install from source ===

For other ways to access Goby (via version control software, from source, etc.) see InstallFromSource
