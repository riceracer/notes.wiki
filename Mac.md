# Improve terminal prompt

    vi ~/.bash_profile

    # in file:
    export PS1="\[\033[36m\]\u\[\033[m\]@\[\033[32m\]\h:\[\033[33;1m\]\w\[\033[m\] \$ "
    export CLICOLOR=1

# JAVA_HOME

in .bash_profile:

    export JAVA_HOME=$(/usr/libexec/java_home)
