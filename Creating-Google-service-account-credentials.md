# Creating Google service account credentials

Google Groups uses a domain service account to manage groups through API calls.

## Steps

### Getting the Oauth 2 credentials

Note that the account you use to create the project will own the project. You might
want to create a separate account in your domain for the app itself. Alternatively,
if you already have a Google project then you can create a service account within it.

1. Log in as the service user to gmail
1. Navigate to the service console and [create a project](https://console.developers.google.com/projectcreate). Name it similar to the app.
1. Make sure the project is now selected up beside the google API logo, then go to credentials -> manage service accounts -> Create service account
1. Set the name the same as the AD name. Skip adding permissions
1. On the final page click “Create Key”, select JSON format. Click Create, then Done
    1. The downloaded file contains all your credentials. Keep it safe!
    1. Record the Client ID
1. In Library, enable Admin SDK and Groups Settings API

### Add the necessary access to the Google Domain

You will need to be a Google domain administrator to do this.

1. Go to [admin.google.com](https://admin.google.com/) -> Admin Roles
1. In Group Admins, add the service’s account
1. Go to Security -> API Controls -> [Domain Wide Delegation](https://admin.google.com/u/1/ac/owl/domainwidedelegation?hl=en)
1. Create a new entry. Paste the client ID, and add the following values in scopes:

```
https://www.googleapis.com/auth/admin.directory.group,https://www.googleapis.com/auth/admin.directory.user.readonly,https://www.googleapis.com/auth/apps.groups.settings
```

### Filling in the app config

The ZIP you downloaded from the Google Project service account page will contain a JSON file
with a number of fields you need to copy into your Google Groups App config.json. Take each
field from the example config and replace it with the corresponding value from the ZIP.

Note that the scopes field will be unchanged - this is the same across all deployments of the
app and is not credentials specific.