Open https://firebase.google.com/docs/reference/fcm/rest/v1/projects.messages/send

Fill `parent` with `projects/letsopen-co`

Fill `Request body` with 

> "message": {
>     "notification": {
>       "title": "You need 3 friends on Open to chat",
>       "body": "For anonymity, bla-bla-bla"
>     },
>     "data": {
>       "action": "openInviteContacts"
>     },
>     "token": "ejiH3Yt0KkYRjkkTjNY7H6:APA91bF0Kt2Wgj-1M5PC6eYl1JR8lfgerB11K7qsHSAGG0eKNBOwAwTzUlYaBXd1jNV370sq1Mqo5qA8VsXEwvVEM3sNkGqpJ6m_G50Kf07-oZM0qiRvTccLSL7LHZcFc8lKB_Vx-7I-",
>     "fcmOptions": {
>       "analyticsLabel": "activation_24h"
>     },
>     "apns": {
>       "headers": {
>         "apns-priority": "10"
>       },
>       "payload": {
>         "aps": {
>           "category": "startNewConversation"
>         }
>       }
>     },
>     "android": {
>       "priority": "HIGH",
>       "notification": {
>         "channelId": "General updates"
>       }
>     }
>   }