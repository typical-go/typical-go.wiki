## Usage 

```bash
typical-go new [project_name]
```

## Process

1. Generate project folder
2. Generate typical layout (`app`, `cmd`, `config`, `typical`) in project folder
3. Generate context meta-data in JSON format 
4. Generate main function in `cmd/app/main.go` and `cmd/typical-dev-tool/main.go`
5. Convert context meta-data to typical context in `typical/init.go`
6. Download `prepare.go` from the respective archetype. 
7. Get all dependencies for `prepare.go` by using `go get ./...`
8. Run `prepare.go`
9. Remove `prepare.go` file
10. Remove all unused dependencies using `go mod tidy`

## Authors

- Iman Tunggono
- Galih Widyarta
