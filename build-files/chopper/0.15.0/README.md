<!-- 
Please edit this readme with some basic information about the tool and how to use this container. 
- Include information about databases and additional files that are included.
- Keep it short - you don't need to recreate the documentation from the creators.
- Do not just copy and paste the readme or help for the tool. 
-->

# <program> chopper

Main tool: [chopper](https://github.com/wdecoster/chopper)
  
Code repository: https://github.com/wdecoster/chopper

Basic information on how to use this tool:
- executable: chopper
- help: --help
- version: --version
- description: This tool, intended for long read sequencing such as PacBio or ONT, filters and trims a fastq or unaligned BAM (uBAM) file.


## Example Usage

```bash
chopper -q 10 -l 500 -i reads.fastq > filtered.fastq
```

  
<!-- Example README
# pasty container

Main tool: [pasty](https://github.com/rpetit3/pasty)

Code repository: https://github.com/rpetit3/pasty

Additional tools:
- ncbi-blast+: 2.12.0
- python: 3.10.6

Basic information on how to use this tool:
- executable: pasty
- help: --help
- version: --version
- description: "A tool easily taken advantage of for in silico serogrouping of Pseudomonas aeruginosa isolates from genome assemblies"

Additional information:  
  
Full documentation: [https://github.com/rpetit3/pasty](https://github.com/rpetit3/pasty)

## Example Usage

```bash
pasty --assembly /pasty-1.0.2/test/O1-GCF_000504045.fna.gz --prefix O1-GCF_000504045
``` 
-->
