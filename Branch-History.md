## Master
This branch hosts the latest stable code which should be used by someone for installation. No direct commits or pull requests are to be sent to this branch. Periodically, the master branch gets fast forwarded to the latest stable commit of Dev branch.

## Dev
This branch holds the code that is development currently and should be used by the developers. All the pull requests come into this branch. There shall not be any direct code commits onto the dev branch.

## Dev-tests
Personal working branch of Prasad Talasila. You can safely ignore this branch.

## gh-pages
Hosts the `sphinx` documentation auto-generated in travis. No manual commits on this branch.

## v.\*.\*

All the version releases. For example `v1.0.0`


## pip-broken
This branch contains code that corresponds to Rohan Goel's attempts at generating a PIP package. It was an unsuccessful attempt. We shall get back to this at a later stage. For now, the code has to be downloaded and run as is; coders can still include the modules in IRCLogParser in their code base.