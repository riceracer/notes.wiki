# Port forward

    kubectl port-forward kafka-0 9192:9092 &

# Copy file from remote pod to local context

    kubectl cp <PODNAME>:tmp/output.csv output.csv
