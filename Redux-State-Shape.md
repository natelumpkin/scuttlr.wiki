```JS
store = {
    session: {},
    posts: {
        allPosts {
            <postId>: {
                id: <>,
                authorId: <>,
                title: <>,
                media: [
                    <mediaId>: {
                        id: <>,
                        postId: <>,
                        contentType: <>,
                        content: <>
                    }
                ]
            }
        },
        singlePost {
            id: <>,
            authorId: <>,
            title: <>,
            media: [
                <mediaId>: {
                    id: <>,
                    postId: <>,
                    contentType: <>,
                    content: <>
                }
            ]
        }
    },
    comments: {
        post: {
            <commentId>: {
                id: <>,
                postId: <>,
                userId: <>,
                comment: <>
            }
        }
    },
    follows: {
        user: {
            <followId>: {
                id: <>,
                followerId: <>,
                followingId: <>
            }
        }
    },
    likes: {
        post: {
            <likeId>: {
                id: <>,
                userId: <>,
                postId: <>
            }
        }
    }
}
```