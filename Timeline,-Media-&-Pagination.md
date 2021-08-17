### Timeline

Interactions with your timeline happen through the Timeline struct, of which an instance can be accessed through `insta.Timeline`. The Timeline struct represents the entire left window in the Instagram app, and includes all posts and the tray at the top of the screen, which contains both stories and broadcasts (live streams).

```go
...

tl := insta.Timeline
fmt.Printf("%d posts have been fetched", len(tl.Items))
```

The story circles at the top of your screen in the app are a collection of all story media items posted by that single user. This group is represented by the `Reel` struct in goinsta. To fetch the story groups, you can access them directly, or through the helper method:
```go
// Direct access
stories := intsa.Timeline.Tray.Stories 

// Helper method
stories := insta.Timeline.Stories()
```
Likewise, if there are any broadcasts happening at the moment, they can be accessed directly or indirectly:
```go
// Direct access of []Broadcast, with len == 0 if no one is currently live
live := insta.Timeline.Tray.Broadcasts

// Helper method
live := insta.Timeline.Broadcasts()
```

### Pagination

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

To fetch all items, you can leave out the index check. Be careful with this though, as if the resource you are paginating is practically never-ending you will get up making a massive amount of requests in a short amount of time, resulting in a temporary HTTP status 429 (too many requests), and risk your account getting flagged or even blocked. This can be useful if you want to fetch all user posts for example. It is also a good idea to implement a (random) sleep timer in the loop, `time.Sleep(3 * time.Second)`.
```go

for tl.Next() {
    fmt.Println("Fetched %d posts in last request", len(tl.NumResults))
}
if err := tl.Error(); err != nil && err != ErrNoMore {
    ...
}
```