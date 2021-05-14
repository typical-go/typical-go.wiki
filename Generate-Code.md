`typgen` is similar with [`go generate`](https://blog.golang.org/generate) except it provide in-code implementation with java-like annotation support

Add generate task in [project-descriptor](#project-descriptor)
```go
var descriptor = typgo.Descriptor{
	
	Tasks: []typgo.Tasker{
		&typgen.Generator{
			Processor: typgen.Processors{
				// add annotation director
			},
		},
	
	},
}

```

The directive is similar with java except the parameter in [StructTag](https://www.digitalocean.com/community/tutorials/how-to-use-struct-tags-in-go) format
```go
// @mytag (key1:"val1" key2:"val2")
func myFunc(){
}
```

Trigger generate task
```
$ ./typicalw generate
```
