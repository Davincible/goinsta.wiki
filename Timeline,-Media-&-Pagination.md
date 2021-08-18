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

While fetching more posts of the current feed will be discussed below in the pagination section, you can also check for new posts. In the app, this is called the `pull_to_refresh` (pulling up on the timeline), which will show you a new or updated timeline. 

```go
...

err := insta.Timeline.Refresh()
````

By default, fetching more posts of any feed will append to the existing list of posts. The above method will clear the current list of posts, set the `pull_to_fefresh` flag, and fetch the first few items in the timeline. All of these can also be done manually if you for example wish to refresh without deleting the current items.

```go
func (tl *Timeline) Refresh() error {
	tl.ClearPosts()
	tl.SetPullRefresh()
	if !tl.Next() {
		return tl.err
	}
	return nil
}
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

To fetch all items, you can leave out the index check. Be careful with this though, as if the resource you are paginating is practically never-ending you will get up making a massive amount of requests in a short amount of time, resulting in a temporary HTTP status 429 (too many requests), and risk your account getting flagged or even blocked. This can be useful if you want to fetch all user posts for example. It is also a good idea to implement a sleep timer in the loop, e.g.  `time.Sleep(3 * time.Second)`.

```go

for tl.Next() {
    fmt.Println("Fetched %d posts in last request", len(tl.NumResults))
}
if err := tl.Error(); err != nil && err != ErrNoMore {
    ...
}
```

### Media

All media items, whether a timeline photo, video, story or IGTV, are all stored in the `Item` struct. This is aimed to a one size fits all solution as much as possible. As such, not all fields will be populated with every media item. You can check which fields are relevant for you by printing out the entire struct `fmt.Printf("%+v\n", item)`, and reading through the struct.

The media struct also provides various methods that are useful for most media items.

```go
// Double tap that post
err := post.Like()

// Undo that mistake
err := post.Unlike()

// Disclose your admiration
err := post.Comment("Absolutely fabulous!")

// Used for stories & highlights
err := post.Reply("So cute <3")

// Get rid of that shame
err := post.Delete()

// Collect all that thirst
// Returns a list of all hashtags used in a post caption
tags := post.Hashtags()

// Fetch list of fanboys
err := post.SyncLikers()

// Save it to a secret folder
// Folders can be created automagically, if file name is "", default name will be used
// Downloads will always be in the best possible quality
err := post.Download(folderName, fileName)
```

Other methods:

```go
// Fetch the offensiveness score of a comment on a post.
// No need to call this manually, as item.Commen() will automatically call this 
//   before posting any comment
func (item *Item) CommentCheckOffensive(comment string) (*CommentOffensive, error)

// Convert the item.MediaType to a human readable string
func (item *Item) MediaToString() string
func (item *Item) PreviewComments() []Comment
func (item *Item) Save() error
func (item *Item) SaveTo(c *Collection) error
func (item *Item) StoryIsCloseFriends() bool
func (item *Item) SyncLikers() error
func (item *Item) TopLikers() []string
func (item *Item) Unsave() error

```