# Unix

## Files

- /usr/local/sbin # takes precedence over /usr/sbin
- /usr/sbin # macOS SIP
- /usr/local/bin # executables in /usr/local/bin/ take precedence over /usr/bin/
- /usr/bin # macOS SIP
- ~/.local/bin
- ~/.local/share/<app>
- /etc/group

## Variables
```
# POSIX standard (IEEE Std 1003.1)
echo $TMPDIR
TMPDIR_FILE=$(mktemp)
TMPDIR_DIR=$(mktemp -d)
```

## Shell

```
# default shell
echo $SHELL
# current shell
ps -o comm= $$
type -a <name>
command -v|-V <name>
# search PATH for executable files matching the given filename
which <filename>
```

### Redirections

Redirect both STDOUT and STDERR to /dev/null.
Redirect STDERR to STDOUT and STDOUT to /dev/null.
```
command >/dev/null 2>&1
```

Redirect only STDOUT to /dev/null, while STDERR is redirected to STDOUT, which is redirected to /dev/null
```
command 2>&1 >/dev/null
```

## gpg
```
gpg --full-generate-key
gpg --export <key-id(email-address)> > public.key
gpg --export <key-id(email-address)> | base64 [-w 0] > publicbase64.key
gpg --export-secret-keys <key-id(email-address)> > private.key

## gpg --decrypt
gpg --import private.key
echo "<encrypted-secret>" | base64 -d | gpg --decrypt
```

## rsync
```
# -a = archive, -v = verbose, -n = dry-run, -hh = human readable
rsync -avn -hh --stats --ignore-existing --no-perms --no-owner --no-group /path/to/Documents-cp/ /path/to/Documents/
rsync -av -hh --progress --ignore-existing --no-perms --no-owner --no-group /path/to/Documents-cp/ /path/to/Documents/
```
