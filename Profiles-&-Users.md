In goinsta, there are two structs related to user accounts, aka profiles. The first is the `Profile` struct, a convenient all-encompassing instance containing all profile-related content. The second is the `User` struct, representing only the account information, and used throughout all of goinsta whenever a user is referenced.

### Profiles

The `Profile` struct represents the complete collection of information a user account might have. This includes account info, feed posts, stories, highlights, and IGTV posts. Its primary purpose is to provide a convenient single access point for all info and media related to an account. It is important to distinguish the `Profile` and `Profiles` struct, however. The former is everything previously described, and the latter is one of the main goinsta instances exposing methods to fetch a user by either ID or name, although these should be used sparingly, it is better to use the Searchbar methods to find a user. The `Profile` struct is primarily used in combination with the search functionalities, as a search query can return a 


