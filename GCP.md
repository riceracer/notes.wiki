# gcloud tool

## init

Run this to set tool context before other commands:

    gcloud init

## copy from storage to local host

    export BUCKET=my-bucket-name
    gsutil -m cp gs://$BUCKET/path/to/files/* .

* the -m flag makes copy operations must faster when using wildcards