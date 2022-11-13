```LUA
store = {
    session: {},
    posts: {
        allPosts: [
            <postId>: {
                id: <>,
                userId: <>,
                title: <>,
                postType: <>,
                text: <>,
                notes: <>
                Media: [
                    <mediaId>: {
                        id: <>,
                        postId: <>,
                        mediaType: <>,
                        mediaUrl: <>
                    }
                ],
                User: {
                    id: <>,
                    username: <>,
                    profileImageUrl: <>,
                    following: <>
                }
            }
        ],
        userPosts: [
            <postId>: {
                id: <>,
                userId: <>,
                title: <>,
                postType: <>,
                text: <>,
                notes: <>
                Media: [
                    <mediaId>: {
                        id: <>,
                        postId: <>,
                        mediaType: <>,
                        mediaUrl: <>
                    }
                ]
            }
        ]
    },
    comments: {
        posts: {
            <postId>: {
                <commentId>: {
                    comment: <>,
                    User: {
                        id: <>,
                        username: <>,
                        profileImageUrl: <>,
                        following: <>
                    }
                }
            }
        }
    },
    follows: {
        followers: {
            <userId>: {
                id: <>,
                username: <>,
                profileImageUrl: <>,
                following: <>
            }
        }
        following: {
            <userId>: {
                id: <>,
                username: <>,
                profileImageUrl: <>,
                following: <>
            }
        }
    },
    likes: {
        posts: {
            <postId>: {
                <userId>: {
                      id: <>,
                      username: <>,
                      profileImageUrl: <>,
                      following: <>
                    }
                }
            }
        }
    }
}
```