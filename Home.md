Git on pc

GitHub desktop from  desktop.github.com
Ruby w/ devkit from [rubyinstaller.org/downloads](http://rubyinstaller.org/downloads)
Atom - can’t download after 15 dec 2022
Node.js from [nodes.org/en](http://nodes.org/en).  16.17.0 LTS
git from git-scm.com/downloads 

XXX. Sign in GitHub… makes GD easier

Run GD install.   Do sign in.  Always allow GitHub to open pages
  Clone repository from internet
  choose local path - think about this.  Not on network!

Ruby - use defaults, run ridk install (sassc)

Clone other repos

Install Atom.  Add personal token in settings / dev settings

Install node - install tools/dependancies including chocolaty

Install git.   I choose atom for editor.   Use git default
Git for windows added git bash. 

-- Start a command prompt (git bash, or a command prompt with ruby)
Cd to a repository
	> cd d:\github\[frtib.gov](http://frtib.gov/)
Install bundler
	> gem install bundler
Install Jekyll
	> gem install Jekyll
	(a bunch of gems will be installed. Dependencies for Jekyll


— Get all the other things the project needs
	> bundle update
	> bundle install
	> npm update     (slow)
	> npm install
And if its a users 3.0 site
	> npx gulp compile