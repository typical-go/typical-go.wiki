Generate mock using [gomock](https://github.com/golang/mock) with annotation
```
$ ./typicalw mock
```

Add generate mock task
```go
genMock := &typmock.GoMock{
   Sources: []string{"internal"},
}
```

Add `@mock` annotation to the interface
```go
// Reader responsible to read
// @mock
type Reader interface{
    Read()
}
```