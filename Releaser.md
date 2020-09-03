# Releaser

Typical-Go provide project releaser

## Enable Releaser 

Add command release in typical-build `tools/typical-build`
```go
var descriptor = typgo.Descriptor{

   Cmds: []typgo.Cmd{
      // release
      &typrls.ReleaseCmd{
         Before: typgo.BuildCmdRuns{"test", "compile"},
         Action: &typrls.ReleaseProject{
            Validator: typrls.DefaultValidator,
            Releaser: typrls.Releasers{
               &typrls.CrossCompiler{Targets: []typrls.Target{"linux/amd64", "darwin/amd64"}},
               &typrls.Github{Owner: "user", Repo: "projectname"},
            },
         },
      },
   },
}
```
