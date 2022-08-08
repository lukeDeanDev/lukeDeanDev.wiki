My guide for setting up a new computer for doing work, especially JavaScript work.

Assume that all of this information is out of date, since everything I depend on is constantly evolving.

# Permissions and Policies

Don't develop as administrator.  On Windows this means avoid "Run as Administrator" or giving an administrator password.  On Mac this means avoid doing work under sudo when possible.  Developing as administrator can spoil your ability to have personal preferences, magnify the impact of mistakes and attacks, give you a false impression of how well your software is performing, and mask permissions issues that non-administrators would face.  Apply the Principle of Least Access to your daily activities.

On a Windows machine, set up "Developer Mode" or use "Developer Settings".  This is a useful way to easily allow the machine to show you full true filenames, enable symlinks (which you'll want if you work with monorepos), run PowerShell scripts, and other potentially useful things that your coworkers who aren't using Windows will take for granted.

Plan on keeping your work in directories/folders beneath your personal profile.  Doing this makes it clear that you own the files, so you shouldn't ever be prompted for administrator access to work with them.  If you must run aggressive antivirus software, you may want to exclude these folders from scans.

Install your development tools as locally as common sense allows.  On a Mac, create and keep an "Applications" folder in your profile and install things there.

# Git

On Windows, you'll need to install Git.  There's more than one way to do this.  Lately, I've been using https://gitforwindows.org/ and letting it do whatever the mainstream solution of the day is for credential management.

On Mac, there is a preinstalled Git.  `.gitconfig` controls which command line editor it will use when a command line editor is needed.

```
git config --global core.editor "nano"
git config --global user.name "my name"
git config --global user.email "my email"
git config --global pull.rebase false
git config --global diff.external "/Users/path-to/bc.sh"
git config --global core.excludesFile '~/.gitignore'
```
That last one allows us to register a global .gitignore.  This is useful on a Mac because the Finder app tends to strew .DS_Store files all over the place.

```
~/.gitignore
---------------
.DS_Store
```

# Beyond Compare

Install Beyond Compare from https://www.scootersoftware.com/

It's available on all platforms and is licensed by user for a very reasonable price, so you can have it on every machine you work with.  You can easily compare anything with this tool (even PDFs!) in a visual and configurable way.  I can't get out of bed in the morning without this tool.

Set it up to be your git diff interface.  Create a little wrapper script that can launch Beyond Compare in your development folder under your profile called "bc.sh", make it executable, and fill it with
```
#!/bin/sh
"C:\Users\{MyId}\AppData\Local\Beyond Compare 4\bcomp.exe" "$2" "$5" | cat
```
or 
```
#!/bin/sh
"C:\Program Files\Beyond Compare 4\bcomp.exe" "$2" "$5" | cat
```
if you installed Beyond Compare globally.

On Mac, it's the same thing except you have to go dig `bcomp` out of the `Beyond Compare.app`, so something like
```
#!/bin/sh
"/Users/{MyId}/Applications/Beyond Compare.app/Contents/MacOS/bcomp" "$2" "$5" | cat
```

The numbered arguments pull values from this list of seven things which git will call this script with:
```
path old-file old-hex old-mode new-file new-hex new-mode
```

Now tell git to use this for diffs.  There's a way to do this with the `git config` command line, but you can also just edit the .gitconfig file that's in your profile folder.  It should look something like this:
```
[diff]
	external = C:/{PathToThatScriptWeJustMade}/bc.sh
[user]
	email = My@Email
	name = My Name
```

Whenever you run a `git diff`, Beyond Compare will show you the diff.  Note that I only intend to use this for showing me diffs, not interactively merging the diffs.  That's a different format, and frankly, I've never been comfortable using interactive tools for doing three-way merges - I always edit my branch and resolve the conflicts manually.  Remember `git pull` before `git push` and you can avoid or at least locally solve most conflicts before they happen.

# Node.js

Node.js moves fast.  You'll want to make it easy to upgrade.  You'll probably also want to make it easy to switch back and forth between different versions for troubleshooting or maintaining different projects that are running on different versions.  This is what `nvm`, Node Version Manager, is for.

On Windows, get and use `https://github.com/coreybutler/nvm-windows` instead of installing Node.js or npm directly.

Sometimes I use `yarn` instead of `npm` as my package manager.  My preference has waffled back and forth over the years.  If you're going to use yarn, it's better to install it directly rather than using npm to install yarn as a global package.  This is recommended by the yarn team, and it also allows you to automatically get updates as yarn evolves.  https://yarnpkg.com

I try to avoid globally installing packages.  Globally-installed packages become undocumented dependencies for projects which introduce confusion, and it's not possible for different projects to require different versions of such packages.

# Atom

Atom is my favorite code editor.  It's lightweight, but extensible.  It's open source.  https://atom.io

_Sadly, it's also being sunset..._

_I guess I need to put my VSCode config here once I get comfortable with one._

## Atom tips

Create the `.atom/recovery` folder in your profile if you run into locking problems.  This was once a workaround for a bug.  I don't know the current state of it.

## Atom plugins

- `linter-eslint-node` or `linter-eslint` for older eslint : "Lint JavaScript on the fly, using ESLint"
- `language-babel` : "JavaScript ES201x, React JSX, Flow and GraphQL Grammar. Babel Transpiler"
- `prettier-atom` : "Atom plugin for formatting JavaScript using prettier with (optional) prettier-eslint integration"
- And then there are a number of language-specific plugins that can be useful, like `language-powershell` and `language-vue` if you need those.

