[typapp](pkg/typapp) package is application framework with dependency injection and graceful shutdown. It using reflection-based dependency injection ([dig](https://github.com/uber-go/dig)). 

### Dependency Injection

It is similar with [fx](https://github.com/uber-go/fx) except encourage global state. 
```go
typapp.Reset() // make sure constructor and container is empty (optional)
typapp.Provide("", func() string { return "world" })

err := typapp.Invoke(func(text string) {
   fmt.Printf("hello %s\n", text)
})
if err != nil {
   log.Fatal(err)
}

// Output: hello world
```

### Ctor Annotation

Use `@ctor` to add constructor and import the side-effect to initiate provide constructor
```go
import _ "PROJECT_PACKAGE/internal/generated/ctor" // import the side-effect

// @ctor
func GetName() string{ return "World" }

// @ctor (name:"other")
func GetOtherName() string{ return "Other" }

func main(){
    typapp.Invoke(func(name string){
        fmt.Printf("Hello %s\n", name)
    })
}
```

Add annotation processor in [generator](#generate-code) and trigger generate
```go
generator := &typgen.Generator{
   Processor: typgen.Processors{
      &typapp.CtorAnnot{}, // add CtorAnnot
   },
}
```

### Named Values

Using `dig.In` for named values (https://godoc.org/go.uber.org/dig#hdr-Named_Values)
```go
typapp.Provide("t1", func() string { return "hello" }) // provide same type
typapp.Provide("t2", func() string { return "world" }) // provide same type

type param struct {
   dig.In
   Text1 string `name:"t1"`
   Text2 string `name:"t2"`
}

printHello := func(p param) {
   fmt.Printf("%s %s\n", p.Text1, p.Text2)
}

if err := typapp.Invoke(printHello); err != nil {
   log.Fatal(err)
}

// Output: hello world
```


### Gracefully Stop

Use `StartApp()` to support gracefully stop
```go
typapp.Provide("", func() string { return "world" })

startFn := func(text string) { fmt.Printf("hello %s\n", text) }
stopFn := func() { fmt.Println("bye2") }

if err := typapp.StartApp(startFn, stopFn); err != nil {
   log.Fatal(err)
}

// Output: hello world
// bye2
```

