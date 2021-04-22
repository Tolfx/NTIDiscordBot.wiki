# User API

**GET** - `/api/get/user-information`
```
Gets current logged in user information.
```
Response: 
`
{
    avatar: string | null;
    bot: boolean;
    createdAt: Date;
    createdTimestamp: number;
    defaultAvatarURL: string;
    id: Snowflake<string>;
    presence: [Presence](https://discord.js.org/#/docs/main/stable/class/Presence);
    tag: string;
    username: string;
}
`

***

