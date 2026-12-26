# Readme
nextflow
#!/usr/bin/env nextflow

nextflow.enable.dsl=2

params.reads = "data/*_{R1,R2}.fastq.gz"

process FASTQC {

    tag "$sample"

    input:
    tuple val(sample), path(reads)

    output:
    path "*_fastqc.html", emit: reports
    path "*_fastqc.zip", emit: archives

    script:
    """
    fastqc ${reads.join(' ')}
    """
}

workflow {

    Channel
        .fromFilePairs(params.reads, checkIfExists: true)
        .set { samples }

    FASTQC(samples)
}

