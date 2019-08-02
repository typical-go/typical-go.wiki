## Usage 

```bash
typical-go new [project_name]
```

## Process

1. Generate project folder
2. Download/generate `project.json` in `.typical_install`
3. Download/generate `archetype.json`in `.typical_install`
2. Generate project layout based on `archetype.json`
4. Generate main function based on `archetype.json`
5. Generate typical context based on `project.json` and `archetype.json`
7. Get all dependencies for `prepare.go` by using `go get ./...`
8. Remove `.typical_install`
10. Remove all unused dependencies using `go mod tidy`

## Authors

- Iman Tunggono
- Galih Widyarta