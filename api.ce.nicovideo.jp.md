This is one of the primary APIs that the applications contact. Many, many things are done here, like authentication, fetching user / community / video information, and reporting StreetPass Marketing data (for 3DS version only).  
For Wii U, all responses must be returned in an XML format.  
For 3DS, most responses must be returned in a JSON format, although there are times when the application requires an XML format response instead.  
The requested format is sent in the `__format` query parameter.
For endpoints that require authentication, the `X-NICOVITA-SESSION` header must be set to a valid session key.
**If an endpoint doesn't have "Authentication Required", then just use authentication for it anyway to be safe.** There isn't much info about these APIs anywhere, so...
## Random notes
1. It seems most of the APIs here were originally used in the PlayStation Vita application, and there are remnants of that, such as the session key header (for auth required endpoints) being `X-NICOVITA-SESSION`, as well as there being random mentions of `vita` in some responses.
2. Thumbnails **must** be in JPEG format (for some reason). If it is a different format, the application will fail to load the image.
3. In XML responses, the root element's name seemed to differ, depending on what endpoint the application was accessing. However, after some testing, it seems it actually doesn't matter... (except for one)  
Still, the names seen were:  
* `<niconico_response>`
* `<nicolive_video_response>`
* `<nicovideo_watch_response>`
* `<nicovideo_genre_response>`
* `<getplayerstatus>` **this is the exception**

# Authentication
## POST /secureapi/v1/ntticket2authcode
After getting a service token from Nintendo Network, the application will go here to get an authentication code for login.  

**JSON:**  
```
{
    "niconico_response": {
        "@status": "ok",
        "auth_code": "abcd1234",
        "expire_time": 1690000000
    }
}
```

**XML:**  
```
<?xml version="1.0" encoding="UTF-8"?>
<niconico_response status="ok">
    <auth_code>abcd1234</auth_code>
    <expire_time>1690000000</expire_time>
</niconico_response>
```
## POST /api/v1/login
After getting an authentication code, the application will go here to log into the niconico account associated with the user's Nintendo Network ID. This endpoint should only return a response in XML format.  

**XML:**  
```
<?xml version="1.0" encoding="UTF-8"?>
<niconico_response status="ok">
	<user_id>1</user_id>
	<session_key>1234abcd</session_key>
	<expire>1690000000</expire>
</niconico_response>
```
## POST /api/v1/session.create
I do not have much information on this endpoint, unfortunately. However, it _may_ set the cookie `nicosid`.
## GET /api/v1/session.alive
**Authentication Required**
Just seems to check whether or not a session is still valid.  

**JSON:**
```
{
	"niconico_response": {
		"@status": "ok"
	}
}
```
**XML (?):**
```
<?xml version="1.0" encoding="UTF-8"?>
<niconico_response status="ok">
</niconico_response>
```
# Miscellaneous
## GET /api/v1/system.resource
It returns different data depending on the `key` query parameter.  
It also only returns plain text data, with a value having a new line.  
Known `key`s are:  
* `3ds_ce_trend_tag`
* `ngword`

`3ds_ce_trend_tag` returns currently trending video tags, and one random tag is shown on the "Popular Tags" page in the Watch Videos/Live Streams TOP screen. All are shown once the user enters the page.  
`ngword` likely returns possibly offensive words, so the application can block comments that contain those words.
## GET /api/v1/system.unixtime
It simply returns the current Unix timestamp in plain text.  
On 3DS, this is used for checking the correct time when the user attempts to access StreetPass Marketing. If the system time does not match the time sent by the server, the application will show a message that StreetPass Marketing depends on the correct time, and that the user should set it correctly in System Settings.
## GET /api/v1/achieve.set
Seems to just be for analytics. It returns nothing, and is requested if an error occurred within the application.

# Users
## GET /api/v1/user.info
**Authentication Required**
This provides information about a user, and sends less information if the user requested is not the user logged in.  
If the user requested is not the user logged in, `prefecture`, `birthday`, `sex`, `country`, `description`, `additionals`, and `options` are omitted. Or, for `prefecture`, `birthday`, `sex`, and `country`, they may just be set to "非公開" (Private).  
To get info on another user, the `user_id` query parameter must be set.  

**JSON:**  
```
{
	"niconico_response": {
		"@status": "ok",
		"user": {
			"id": "1",
			"nickname": "User",
			"prefecture": "Other(overseas)",
			"birthday": "1980-01-01",
			"sex": "非公開",
			"country": "United States",
			"description": "",
			"thumbnail_url": "http://example.com/avatar.jpg"
		},
		"additionals": {
			"user_premium": {
				"is_user_premium": "0"
			}
		},
		"vita_option": {
			"user_secret": "0"
		},
		"options": {
			"preferences": {
				"authorizations": {
					"readable": {
						"myvideo": "public",
						"openlist": "public"
					}
				}
			}
		}
	}
}
```
**XML:**
```
<?xml version="1.0" encoding="UTF-8"?>
<niconico_response status="ok">
	<user>
		<id>1</id>
		<nickname>User</nickname>
		<prefecture>Other(overseas)</prefecture>
		<birthday>1980-01-01</birthday>
		<sex>非公開</sex>
		<country>United States</country>
		<language>en-us</language>
		<thumbnail_url>https://example.com/thumbnail.jpg</thumbnail_url>
		<additionals>
			<user_premium>
				<is_user_premium>0</is_user_premium>
			</user_premium>
		</additionals>
		<vita_option>
			<user_secret>0</user_secret>
			<simple_register_profile>0</simple_register_profile>
		</vita_option>
	</user>
</niconico_response>
```
## GET /api/v1/user.premium
**Authentication Required**

This provides information on whether or not the user has a Premium membership, and when it will expire (if they do have one).  
`expire_time` is a Unix timestamp of the expiry date, and is omitted if the user does not have a Premium membership.  

**JSON:**  
```
{
	"niconico_response": {
		"@status": "ok",
		"premium": "1",
		"expire_time": "1775251884"
	}
}
```
**XML:**  
```
<?xml version="1.0" encoding="UTF-8"?>
<niconico_response status="ok">
	<premium>1</premium>
	<expire_time>1775251884</expire_time>
</niconico_response>
```
# Videos
## GET /nicoapi/v1/video.popular.ranking3ds
This is the endpoint used for the "Popular videos on Nintendo 3DS right now!" page on the Watch Videos/Live Streams TOP screen.  

**JSON:**
```
{
	"niconico_response": {
		"@status": "ok",
		"count": 1,
		"video_info": [{
			"video": {
				"id": "sm00000000",
				"user_id": "1",
				"deleted": "0",
				"title": "Video Title",
				"description": "Video Description",
				"length_in_seconds": "120",
				"thumbnail_url": "https://example/thumbnail.jpg",
				"first_retrieve": "2026-01-01T19:00:00+09:00",
				"default_thread": "",
				"view_counter": "0",
				"mylist_counter": "0",
				"option_flag_community": "0",
				"community_id": "",
				"vita_playable": "",
				"ppv_video": "0",
				"provider_type": "regular",
				"options": {
					"@sun": "0",
					"@large_thumbnail": ""
				}
			},
			"thread": {
				"id": "1",
				"num_res": "0",
				"summary": "",
				"group_type": "default"
			}
		}]
	}
}
```
## GET /nicoapi/v1/video.ceranking
This is the endpoint the Wii U application uses to get popular videos.  

**XML:**
```
<?xml version="1.0" encoding="UTF-8"?>
<niconico_response status="ok">
    <count>2</count>
    <total_count>2</total_count>
    <video_info>
        <video>
            <id>sm00000000</id>
            <user_id>1</user_id>
            <deleted>0</deleted>
            <title>Video Title</title>
            <description>Video Description</description>
            <length_in_seconds>120</length_in_seconds>
            <thumbnail_url>https://example/thumbnail.jpg</thumbnail_url>
            <first_retrieve>2026-01-01T19:00:00+09:00</first_retrieve>
            <default_thread></default_thread>
            <view_counter>0</view_counter>
            <mylist_counter>0</mylist_counter>
            <option_flag_community>0</option_flag_community>
            <community_id></community_id>
            <vita_playable></vita_playable>
            <ppv_video>0</ppv_video>
            <provider_type>regular</provider_type>

            <options sun="0" large_thumbnail=""/>
        </video>

        <thread>
            <id>1</id>
            <num_res>0</num_res>
            <summary></summary>
            <group_type>default</group_type>
        </thread>
    </video_info>
</niconico_response>
```
# StreetPass Marketing (すれちがいマーケテイング)
## GET /api/v1/step.reportable
This is the endpoint used to check whether or not the user can submit an "Effort Report" for today. `status` can be either `NOT_REPORTED` or `ALREADY_REPORTED`.  

**JSON:**
```
{
	"niconico_response": {
		"@status": "ok",
		"count": 1,
		"report": {
			"status": "NOT_REPORTED",
			"step": "18000",
			"limit": "99999",
			"timestamp": "1787156515"
		}
	}
}
```
