To allow changes to a frozen study, use `biograph vdb study unfreeze`.

```
$ biograph vdb study delete my_study
The study 'my_study' is frozen and cannot be altered.

$ biograph vdb study unfreeze my_study
Study 'my_study' unfrozen

# bye bye
$ biograph vdb study delete my_study
Removing S3 data for 'my_study'
Dropping SQL partitions for 'my_study'
Study 'my_study' deleted
```

# Getting more help

```
$ biograph vdb study unfreeze --help
usage: biograph vdb study unfreeze [-h] study_name

Allow changes to a study

positional arguments:
  study_name  Name of the study

optional arguments:
  -h, --help  show this help message and exit
```