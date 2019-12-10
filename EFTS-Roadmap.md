next steps:
1. optimize index seeder (bulkingester) by unzip archives as part of download process rather rather ingest archive process to take advantage of SSD storage of instance.
1. investigate killed long submission parsing (> 60s)
1. ingest PDFs (3 month indexedByteCount=19,715GB & indexedDocumentCount=208,729 will increase & may affect prod cluster)

