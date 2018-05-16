Welcome to the hybsearch wiki!

```
npm i -g hybsearch-cli

cd hybsearch/data

parallel --jobs 18 --results ./parallel --eta --progress hybsearch --out-dir ./output '{}' ::: *.{gb,fasta}

#in another terminal
tail -f parallel/1/*/stdout
```