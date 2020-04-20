1. Open https://firebase.google.com/docs/reference/fcm/rest/v1/projects.messages/send

2. Fill `parent` with `projects/letsopen-co`

3. Fill `Request body` with, put the JSON bellow between initial `{}` brackets: 

```
"message": {
    "notification": {
      "title": "Testing notifications",
      "body": "Hey, look at this notification!"
    },
    "data": {
      "action": "openInviteContacts"
    },
    "token": "PUT_YOUR_FCM_TOKEN_HERE",
    "fcmOptions": {
      "analyticsLabel": "activation_24h"
    },
    "apns": {
      "headers": {
        "apns-priority": "10"
      },
      "payload": {
        "aps": {
          "category": "startNewConversation"
        }
      }
    },
    "android": {
      "priority": "HIGH",
      "notification": {
        "channelId": "General updates"
      }
    }
  }
```

4. Fill `token` with you `fcmToken` from `user` model. 

5. Fill `category` with a desired notification's category. 

6. Press execute

