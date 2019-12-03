- corpus structure
    ```text
    corpus_dir
        vocab.json
        tags.json
        dataset.txt
    ```
    - all files are UTF-8 encoded
- `vocab.json`
    - a list of unique CHARs or WORDs that define the vocabulary
    - chars/words that not in the vocabulary will be replaced by `UNKNOWN`
    - examples
        - CHAR-based: `["市", "领", "导", "到", "成", "都", ...]`
        - WORD-based: `["市", "领导", "到", "成都", ...]`
- `tags.json`
    - a list of tags
    - examples
        - WORD SEGMENTATION: `["B", "I"]`
        - NER: `["O", "B-ORG", "I-ORG", ...]`
- `dataset.txt`
    - format
        ```text
        [sentence][\tab][tags]
        ...
        ```
    - examples
        - CHAR-based
            ```text
            市领导到成都...    ["B", "B", "I", "B", "B", "I", ...]
            ...
            ```
        - WORD-based
            ```text
            ["市", "领导", "到", "成都", ...]   ["B", "B", "I", "B", "B", "I", ...]
            ...
            ```