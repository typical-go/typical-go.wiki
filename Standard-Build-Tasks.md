Standard build task for golang project

```go
var descriptor = typgo.Descriptor{
   Tasks: []typgo.Tasker{
      gobuild,
      gotest,
      gorun,
   },
}
```

## Compile Project

Compile the project using [go build](https://golang.org/cmd/go/#hdr-Compile_packages_and_dependencies).
```
$ ./typicalw build
$ ./typicalw b 
$ ./typicalw build [extraArguments...]
```

The default compilation is main package in `cmd/PROJECT_NAME` and output in `bin/PROJECT_NAME`
```go
gobuild := &typgo.GoBuild{}
```

With custom parameter
```go
gobuild := &typgo.GoBuild{
   MainPackage: "cmd/PROJECT_NAME",
   Output:      "bin/PROJECT_NAME",
   Ldflags: typgo.BuildVars{
      "github.com/typical-go/typical-go/pkg/typgo.ProjectName":    "PROJECT_NAME",
      "github.com/typical-go/typical-go/pkg/typgo.ProjectVersion": "v0.0.1",
   },
},
```


## Test Project

Test the project using [go-test](https://golang.org/cmd/go/#hdr-Test_packages) 
```
$ ./typicalw test
$ ./typicalw t 
$ ./typicalw t -coverprofile=cover.out
$ ./typicalw test [extraArguments...]
```

It support [glob pattern](https://en.wikipedia.org/wiki/Glob_(programming)) to include/exclude target package. 
```go
gotest := &typgo.GoTest{
   Includes: []string{"internal/app/**", "pkg/**"},
   Excludes: []string{"internal/app/model"},
}
```

With arguments
```go
gotest := &typgo.GoTest{
   Timeout:  60 * time.Second,
   NoCover:  false,
   Verbose:  false,
   Includes: []string{"internal/app/**", "pkg/**"},
   Excludes: []string{"internal/app/model"},
}
```

## Run Project

Run the project 
```
$ ./typicalw run
$ ./typicalw r
$ ./typicalw r [extraArguments...]
```

Execute annotate and compile before run
```go
run := &typgo.RunBinary{
   Before: typgo.TaskNames{"generate", "build"},
}
```