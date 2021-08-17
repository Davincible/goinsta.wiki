Interactions with your timeline happen through the Timeline struct, of which an instance can be accessed through `insta.Timeline`

```go
...

tl := insta.Timeline
fmt.Printf("%d posts have been fetched", len(tl.Items))
```

As with most feeds or collections in goinsta, pagination happens through the `Next()` method. The return type is a `bool`, true means the request was successful, and false means that either all items have been fetched, or an error occurred during the request. If an error occurred, it can be retrieved using the `Error()` method. If the err returned is `ErrNoMore`, the resource has been exhausted.
```go

for i:=0; tl.Next(); i++ {
    if i == 5 {
        break
    }
    fmt.Println("Fetched %d posts in last request", len(tl.NumResults))
}
if err := tl.Error(); err != nil && err != ErrNoMore {
    ...
}

```
