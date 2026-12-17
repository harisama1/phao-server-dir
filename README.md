# phao-server-dir

Holds `server.json`: the address of the buoy server that is on right now. The buoy app writes it with a token that
can change this repo only. On every change, the workflow checks the address (it must be `null` or
`https://<name>.trycloudflare.com`) and copies it to `server.json` of
[phao-quan-trac](https://github.com/harisama1/phao-quan-trac), which the web page and the buoys read.

The workflow needs the secret `MAIN_REPO_TOKEN`: a fine-grained token with *Contents: Read and write* on
`harisama1/phao-quan-trac` only.
