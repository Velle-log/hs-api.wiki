## Local API Instructions:

Declare following two environment variables providing the email host and it's password
```
EMAIL_HOST_USER='<host_email>'
EMAIL_HOST_PASSWORD='<host_password>'
```
## Pre-requisite for local-development  
While using your own account for sending test emails.
* Go to your google account settings and enable `Less Secure App Access`.

## Instructions to Send Mails

```
from globals.utils.email import send_async_mail


class YourView(APIView):
    def post(self, request, *args, **kwargs):
        # ...
        
        status = send_async_mail(subject, message, recipients)

        # ...
```