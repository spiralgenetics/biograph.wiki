To delete a VCF file from the vdb, use `biograph vdb vcf delete` and provide one or more aids:

```
$ biograph vdb vcf delete a59da37a-2be5-4011-b6ff-ee856b6a6577
Deleting vcf data
```

## Getting more help

```
$ biograph vdb vcf delete --help
usage: biograph vdb vcf delete [-h] aid [aid ...]

Delete a VCF

positional arguments:
  aid         Delete the VCF with this aid

optional arguments:
  -h, --help  show this help message and exit
```