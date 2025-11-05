Build project

```bash
    go build -o gowatcher .
```

Execute script (output is required)

```bash
    ./gowatcher check --input <lien_fichier_source> --output <lien_fichier_resultat>
```
example : 
```bash
    ./gowatcher check --input urls.json --output results.json
```