# Text-based Similarity Pipeline using Word2Vec Embedding

```
# Extracts metadata from DCAT-AP compatible TRIG file.
python3 extractors/extract-metadata-descriptor/dcat-ap-extractor/dcat-ap-extractor.py \
    --input ./data/input/2020.04.20-www.data.gov.cz-no-cuzk.trig
    --output ./data/datasets/

# Perform projection and format conversion. 
python3 processors/refine-descriptor/json-to-csv/json-to-csv.py \
    --input ./data/datasets \
    --output ./data/datasets-title.csv \
    --property title

# Apply UdPipe-based transformation, lematization and filtering to the title.
python3 processors/refine-descriptor/udpipe/udpipe.py \
    -i ./data/datasets-title.csv --input-header \
    -m ./data/czech-pdt-ud-2.5-191206.udpipe -f \
    -o ./data/datasets-title.udpipe-f.csv \

# Convert words to vectors, compute average and store as a descriptor.
python3 processors/map-dataset-to-knowledge/vectorize/reduce.py \
    -i ./data/datasets-title.udpipe-f.csv \
    -m ./data/word2vec-model \
    -o ./data/datasets-title.udpipe-f.word2vec.csv

# Compute similarity matrix.
python3 processors/compute-similarity/basic/matrix.py \
    -i ./data/datasets-title.udpipe-f.word2vec.csv --input-column \
    -t set -d cosine \
    -o .\data\datasets-title.udpipe-f.reduce.word2vec.cosine.csv
```