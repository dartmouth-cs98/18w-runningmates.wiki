```
User: {
	Id,
	First_name,
	Last_name,
	Photos: []
	Bio,
	Gender,
	Stats_shown,
	Other_stats ?
	Privacy_settings,
	Data: {
	Strava : {
		Id,
		...
	},
	NikeRunning: {
		Id,
		...
	}
	...
	}
	Potential facebook info,
	Age,
	Location,
	Matches: [
		Ids,
		...
	],

	Chats: [
	
		chatId : {
			Unread,
		}
		...
	]
	Blocked_users: [
		Ids,
		...
	],
	Filters,
}
Events {
	eventID: {
		userId,
		Event_members: [
			Ids
		],
		Time,
		Location,
		Photo,
		Description
	}
}

Chats {
	Id,
	Members: [
User_ids,
...
],
	Messages [
	Message 
{
		Time,
		User,
		text
	}
]
}
```