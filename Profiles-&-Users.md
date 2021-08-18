In goinsta, there are two structs related to user accounts, aka profiles. The first is the `Profile` struct, a convenient all-encompassing instance containing all profile-related content. The second is the `User` struct, representing only the account information, and used throughout all of goinsta whenever a user is referenced.

### Profiles

The `Profile` struct represents the complete collection of information a user account might have. This includes account info, feed posts, stories, highlights, and IGTV posts. Its primary purpose is to provide a convenient single access point for all info and media related to an account. It is important to distinguish the `Profile` and `Profiles` struct, however. The former is everything previously described, and the latter is one of the main goinsta instances exposing methods to fetch a user by either ID or name, although these should be used sparingly, it is better to use the Searchbar methods to find a user. The `Profile` struct is primarily used in combination with the search functionalities, as a search query for a user will usually return a `Profile` instance.

The single primary entry point to a user's profile, is the visit profile method. This will simulate a search query, if a profile was found matching the argument the click on the search result will be registered, and page information and the first few media items will be fetched (posts, stories, highlights, igtv).

```go
acc := "joeel56"
profile, err := insta.VisitProfile(acc)
if err != nil {
    log.Fatal(err)
}

user := profile.User
fmt.Printf(
    "%s has %d followers, %d posts, and %d IGTV vids\n", 
    acc, user.FollowerCount, user.MediaCount, user.IGTVCount,
)

status := profile.Friendship
if status.FollowedBy {
    fmt.Printf("%s is following you ;)\n", user.FullName)
} else {
    fmt.Printf("Yikes, not followed by %s\n", user.FullName)
}

feed := profile.Feed
fmt.Printtf("%d posts fetched, more available = %v\n", len(feed.Items), feed.MoreAvailable)

stories := profile.Stories
fmt.Printf("%s currently has %d story posts\n", acc, stories.Reel.MediaCount)

highlights := profile.Highlights
fmt.Printf("%s currently has %d highlights\n", len(highlights))

igtv := profile.IGTV
if len(igtv.Items) > 0 {
    fmt.Printf("First IGTV post title is '%s'\n", igtv.Items[0].Title, igtv.Items[0].ViewCount)
}

```

The `Profiles` struct has three main methods
```go
// Directly fetch the User info related to an account name
// Try to avoid this method, and only use it sparingly for testing purposes
user, err := insta.Profile.ByName("f1")

// Directly fetch the User info related to an account by user ID
// This methods should never really be used, but it is provided for the off-chance that you do only have an account ID
user, err := insta.Profiles.ByID("12345")

// This will return a list of users that have been blocked by the currently logged in user
blocked, err := insta.Profiles.Blocked()
```


