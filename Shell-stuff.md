# common

## .aliases
This shall surely grow
```
alias ll='ls -laFO'
```

# zsh

## .zprofile

## .zshrc
To bring in .aliases
```
source $HOME/.aliases
```

# bash

## .profile

## .bashrc
To bring in .aliases
```
if [ -f ~/.aliases ]; then
	. ~/.aliases
fi
```

