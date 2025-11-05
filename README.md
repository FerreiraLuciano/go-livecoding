Build project

```bash
    go build -o gowatcher .
```

Execute check command (output is required)

```bash
    ./gowatcher check --input <lien_fichier_source> --output <lien_fichier_resultat>
```
example : 
```bash
    ./gowatcher check --input urls.json --output results.json
```

Execute add command
```bash
  ./gowatcher add --file <lien_fichier> --name <"Name"> -url <"https://url.com"> --owner <"owner@domain.com">
```

example :
```bash
  ./gowatcher add --file urls.json --name "Amazon" -url "https://amazon.com" --owner "admin@amazon.com"
```