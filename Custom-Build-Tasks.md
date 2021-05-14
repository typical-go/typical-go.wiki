## Call Other Tasks

```go
callOtherTask := &typgo.Task{
   Name:   "other-tasks",
   Usage:  "call other-tasks",
   Action: typgo.TaskNames{"ping", "info", "help"},
},
```

## Call Bash Command

```go
helpTask := &typgo.Task{
   Name:  "help",
   Usage: "print help",
   Action: &typgo.Bash{
      Name:   "go",
      Args:   []string{"help"},
      Stdout: os.Stdout,
   },
},
```

## In-code Implemention

Simple example
```go
pingTask := &typgo.Task{
   Name:  "ping",
   Usage: "print pong",
   Action: typgo.NewAction(func(c *typgo.Context) error {
      c.Info("pong")
      return nil
   }),
}
```

Call bash command
```go
infoTask := &typgo.Task{
   Name:  "info",
   Usage: "print info",
   Action: typgo.NewAction(func(c *typgo.Context) error {
      c.Info("print the info:")
      c.ExecuteBash("go version")
      c.ExecuteBash("git version")
      return nil
   }),
},
```

## Sub Task

```go
databaseTool := &typgo.Task{
   Name:    "database",
   Aliases: []string{"db"},
   Usage:   "database tool",
   SubTasks: []*typgo.Task{
      {
         Name:  "create",
         Usage: "create database",
         Action: typgo.NewAction(...),
      },
      {
         Name:  "drop",
         Usage: "drop database",
         Action: typgo.NewAction(...),
      },
      {
         Name:  "migrate",
         Usage: "migrate database",
         Action: typgo.NewAction(...),
      },
      {
         Name:  "seed",
         Usage: "seed database",
         Action: typgo.NewAction(...),
      },
   },
},
```

## Tasker Interface

Parameterized task by implemented `typgo.Tasker` 
```go
type greetTask struct {
	person string
}

var _ typgo.Tasker = (*greetTask)(nil)
var _ typgo.Action = (*greetTask)(nil)

func (g *greetTask) Task() *typgo.Task {
	return &typgo.Task{
		Name:   "greet",
		Usage:  "greet person",
		Action: g,
	}
}

func (g *greetTask) Execute(c *typgo.Context) error {
	info.Infof("Hello %s\n", g.person)
	return nil
}
```