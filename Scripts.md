## init.sh

```bash
$ ./init.sh -h
Usage: init.sh [-p PORT] [-h|-v] REPOSITORY:TAG
Init a helm chart from a template.

Mandatory arguments:
  REPOSITORY:TAG  The repository and tag of the image to be updated

Options:
  -p PORT         Port number to use
  -h              Print this Help.
  -v              Print script version and exit.
```

## update.sh

```bash
$ ./update -h
Usage: update.sh [<patch>|minor|major] [-h|-v] REPOSITORY:TAG
Update a helm chart

Mandatory arguments:
  REPOSITORY:TAG      The repository and tag of the image to be updated

Optional arguments:
  <patch>|minor|major Semver bump type. Default is patch.

Options:
  -h                  Print this Help.
  -v                  Print script version and exit.
```