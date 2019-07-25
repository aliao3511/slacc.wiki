```js
{ entities: {
    users: {
        11: {
            id: 11,
            username: "Bojack Horseman",
            avatar_url: "horse/man.png"
            message_ids: [13, 16],
            channel_ids: [14]
        },
        20: {
            ...
        },
    },
    messages: {
        13: {
            id: 13,
            body: "burn notice is actually pretty good",
            author_id: 11,
            channel_id: 14,
            reply_ids: [14, 19, 22],
            parent_ids: 8
        },
        18: {
            id: 18,
            body: "pop pop",
            author_id: 19,
            channel_id: 1,
            reply_ids: [8, 32],
            parent_ids: 2
        },
        20: {
            ...
        },
    },
    channels: {
        14: {
            id: 14,
            name: "controversial tv opinions",
            user_ids: [1, 15, 22, 23, 40, 46],
            message_ids: [2, 3, 4, 13, 14, 19, 22, 25, 26]
        },
        16: {
            ...
        },
    },
    workspaces: {
        20: {
            id: 20,
            name: "general hot takes",
            channel_ids: [14, 15]
        },
        24: {
            id: 24,
            name: "real housecats of harlem",
            channel_ids: [12, 43, 45]
        },
        30: {
            ...
        },
    },
    ui: {
        loading: false,
    },
    errors: {
        login: ['invalid username and/or password'],
        message: ['message body cannot be blank'],
        channel: ['channel name cannot be blank']
    },
    session: {
        currentUserId: 2019,
    }
}
```