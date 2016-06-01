You can add authorization data in requests so that servers can check authorization data and decide whether services should be called.

Authorization data contains a string header and an extra string
```go 
type AuthorizationAndServiceMethod struct {
	Authorization string // Authorization
	ServiceMethod string // real ServiceMethod name
	Tag           string // extra tag for Authorization
}
```

ServiceMethod is set by rpcx itself so you don't set it.

The below is a server example:
```go
func main() {
	server := rpcx.NewServer()

	fn := func(p *plugin.AuthorizationAndServiceMethod) error {
		if p.Authorization != "0b79bab50daca910b000d4f1a2b675d604257e42" || p.Tag != "Bearer" {
			fmt.Printf("error: wrong Authorization: %s, %s\n", p.Authorization, p.Tag)
			return errors.New("Authorization failed ")
		}

		fmt.Printf("Authorization success: %+v\n", p)
		return nil
	}

	p := &plugin.AuthorizationServerPlugin{AuthorizationFunc: fn}
	server.PluginContainer.Add(p)

	server.RegisterName("Arith", new(Arith))
	server.Serve("tcp", "127.0.0.1:8972")
}
```

How to authorize is up to you. You can use *OAuth2*, *database*, *cache*, *hard code* and others to implement.
The above is hard coded and clients must pass "0b79bab50daca910b000d4f1a2b675d604257e42" and "Bearer" to call services.

The below is client implementation:
```go
func main() {
	s := &rpcx.DirectClientSelector{Network: "tcp", Address: "127.0.0.1:8972", Timeout: 10 * time.Second}
	client := rpcx.NewClient(s)

	//add Authorization info
	p := plugin.NewAuthorizationClientPlugin("0b79bab50daca910b000d4f1a2b675d604257e42_ABC", "Bearer")
	err := client.PluginContainer.Add(p)
	if err != nil {
		fmt.Printf("can't add auth plugin: %#v\n", err)
	}

	args := &Args{7, 8}
	var reply Reply
	err = client.Call("Arith.Mul", args, &reply)
	if err != nil {
		fmt.Printf("error for Arith: %d*%d, %v \n", args.A, args.B, err)
	} else {
		fmt.Printf("Arith: %d*%d=%d \n", args.A, args.B, reply.C)
	}

	client.Close()
}

```