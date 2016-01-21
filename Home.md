とりあえずOAuth認証かましたら出来ること一覧（ザックリと）

# アクティビティ
イベントやお知らせ、スター、ウォッチリポジトリなどの一覧を取得できたりする。

### Events
* List public events
* List repository events
* List issue events for a repository
* List public events for a network of repositories
* List public events for an organization
* List events that a user has received
* List public events that a user has received
* List events performed by a user
* List public events performed by a user
* List events for an organization

### Event Types & Payloads
* CommitCommentEvent
* CreateEvent
* DeleteEvent
* DeploymentEvent
* DeploymentStatusEvent
* DownloadEvent
* FollowEvent
* ForkEvent
* ForkApplyEvent
* GistEvent
* GollumEvent
* IssueCommentEvent
* IssuesEvent
* MemberEvent
* MembershipEvent
* PageBuildEvent
* PublicEvent
* PullRequestEvent
* PullRequestReviewCommentEvent
* PushEvent
* ReleaseEvent
* RepositoryEvent
* StatusEvent
* TeamAddEvent
* WatchEvent

### Feeds
* List Feeds

### Notifications
* Notification Reasons
* List your notifications
* List your notifications in a repository
* Mark as read
* Mark notifications as read in a repository
* View a single thread
* Mark a thread as read
* Get a Thread Subscription
* Set a Thread Subscription
* Delete a Thread Subscription

### Starring
* List Stargazers
* List repositories being starred
* Check if you are starring a repository
* Star a repository
* Unstar a repository

### Watching
* List watchers
* List repositories being watched
* Get a Repository Subscription
* Set a Repository Subscription
* Delete a Repository Subscription
* Check if you are watching a repository (LEGACY)
* Watch a repository (LEGACY)
* Stop watching a repository (LEGACY)

# Gist
Gistの一覧など、大体の情報は取得できるっぽい

* Authentication
* Truncation
* List gists
* Get a single gist
* Get a specific revision of a gist
* Create a gist
* Edit a gist
* List gist commits
* Star a gist
* Unstar a gist
* Check if a gist is starred
* Fork a gist
* List gist forks
* Delete a gist
* Custom media types

### Comments
* List comments on a gist
* Get a single comment
* Create a comment
* Edit a comment
* Delete a comment
* Custom media types

# Gitデータ
ブランチやタグなどの情報取得や設定

### Blobs
* Get a Blob
* Create a Blob
* Custom media types

### Commits
* Get a Commit
* Create a Commit

### References
* Get a Reference
* Get all References
* Create a Reference
* Update a Reference
* Delete a Reference

### Tags
* Get a Tag
* Create a Tag Object

### Trees
* Get a Tree
* Get a Tree Recursively
* Create a Tree

# イシュー
イシューの取得や設定

* List issues
* List issues for a repository
* Get a single issue
* Create an issue
* Edit an issue
* Custom media types

### Assignees
* List assignees
* Check assignee

### Comments
* List comments on an issue
* List comments in a repository
* Get a single comment
* Create a comment
* Edit a comment
* Delete a comment
* Custom media types

### Events
* List events for an issue
* List events for a repository
* Get a single event

### Labels
* List all labels for this repository
* Get a single label
* Create a label
* Update a label
* Delete a label
* List labels on an issue
* Add labels to an issue
* Remove a label from an issue
* Replace all labels for an issue
* Remove all labels from an issue
* Get labels for every issue in a milestone

### Milestones
* List milestones for a repository
* Get a single milestone
* Create a milestone
* Update a milestone
* Delete a milestone

# 様々なデータ
様々なデータにアクセスできる
・絵文字
・gitignore
・markdown
・メタ（よく分からん・・・）
・Rate Limit
・Licenses

それぞれ一覧が取得できたりする模様

### Emojis
* Lists all the emojis available to use on GitHub.

### Gitignore
* Listing available templates
* Get a single template

### Licenses
* List all licenses
* Get an individual license
* Get a repository's license
* Get the contents of a repository's license

### Markdown
* Render an arbitrary Markdown document
* Render a Markdown document in raw mode

### Meta
* This endpoint provides information about GitHub.com, the service.

### Rate Limit
* The overview documentation describes the rate limit rules.

# オーガナイゼーション
オーガナイゼーションの一覧取得や編集

* List your organizations
* List all organizations
* List user organizations
* Get an organization
* Edit an organization

### Members
* Members list
* Check membership
* Add a member
* Remove a member
* Public members list
* Check public membership
* Publicize a user's membership
* Conceal a user's membership
* Get organization membership
* Add or update organization membership
* Remove organization membership
* List your organization memberships
* Get your organization membership
* Edit your organization membership

### Migrations
* Start a migration
* Get a list of migrations
* Get the status of a migration
* Download a migration archive
* Delete a migration archive
* Unlock a repository

### Teams
* List teams
* Get team
* Create team
* Edit team
* Delete team
* List team members
* Get team member
* Add team member
* Remove team member
* Get team membership
* Add team membership
* Remove team membership
* List team repos
* Check if a team manages a repository
* Add or update team repository
* Remove team repository
* List user teams

### Webhooks
* Scopes & Restrictions
* List hooks
* Get single hook
* Create a hook
* Edit a hook
* Ping a hook
* Delete a hook
* Receiving Webhooks

# Pull Requests
プルリクエストの取得や設定

* Link Relations
* List pull requests
* Get a single pull request
* Create a pull request
* Update a pull request
* List commits on a pull request
* List pull requests files
* Get if a pull request has been merged
* Merge a pull request (Merge Button)
* Custom media types

### Review Comments
* List comments on a pull request
* List comments in a repository
* Get a single comment
* Create a comment
* Edit a comment
* Delete a comment
* Custom media types

# Repositories
* List your repositories
* List user repositories
* List organization repositories
* List all public repositories
* Create
* Get
* Edit
* List contributors
* List languages
* List Teams
* List Tags
* List Branches
* Get Branch
* Enabling and disabling branch protection
* Delete a Repository

### Collaborators
* List collaborators
* Check if a user is a collaborator
* Add user as a collaborator
* Remove user as a collaborator

### Comments
* List commit comments for a repository
* List comments for a single commit
* Create a commit comment
* Get a single commit comment
* Update a commit comment
* Delete a commit comment
* Custom media types

### Commits
* List commits on a repository
* Get a single commit
* Compare two commits

### Contents
* Get the README
* Get contents
* Create a file
* Update a file
* Delete a file
* Get archive link
* Custom media types

### Deploy Keys
* List deploy keys
* Get a deploy key
* Add a new deploy key
* Edit a deploy key
* Remove a deploy key

### Deployments
* List Deployments
* Create a Deployment
* Update a Deployment
* List Deployment Statuses
* Create a Deployment Status

### Downloads
* List downloads for a repository
* Get a single download
* Delete a download

### Forks
* List forks
* Create a fork

### Merging
* Perform a merge

### Pages
* Get information about a Pages site
* List Pages builds
* List latest Pages build

### Releases
* List releases for a repository
* Get a single release
* Get the latest release
* Get a release by tag name
* Create a release
* Edit a release
* Delete a release
* List assets for a release
* Upload a release asset
* Get a single release asset
* Edit a release asset
* Delete a release asset

### Statistics
* Get contributors list with additions, deletions, and commit counts
* Get the last year of commit activity data
* Get the number of additions and deletions per week
* Get the weekly commit count for the repository owner and everyone else
* Get the number of commits per hour in each day

### Statuses
* Create a Status
* List Statuses for a specific Ref
* Get the combined Status for a specific Ref

### Webhooks
* List hooks
* Get single hook
* Create a hook
* Edit a hook
* Test a push hook
* Ping a hook
* Delete a hook
* Receiving Webhooks
* PubSubHubbub

# Search
* Search repositories
* Search code
* Search issues
* Search users
* Text match metadata

# Users
* Get a single user
* Get the authenticated user
* Update the authenticated user
* Get all users

### Emails
* List email addresses for a user
* Add email address(es)
* Delete email address(es)

### Followers
* List followers of a user
* List users followed by another user
* Check if you are following a user
* Check if one user follows another
* Follow a user
* Unfollow a user

### Public Keys
* List public keys for a user
* List your public keys
* Get a single public key
* Create a public key
* Update a public key
* Delete a public key

### Administration (Enterprise)
* Promote an ordinary user to a site administrator
* Demote a site administrator to an ordinary user
* Suspend a user
* Unsuspend a user
