# Devices 
## Check-in
The API supports users check in and out of the gym using their bluetooth devices. The user can add these devices to their user account to be able to use those for checking in. These endpoints are described in the [Apiary documentation](http://docs.smartgym.apiary.io/#reference/devices/checkin-checkout).

Upon interaction with the check in endpoint the API tries to find a user belonging to the posted devices. When a user is found it checks if there's an active user activity, the activity containing one gym session. This activity should start when the user enters the gym and end when the user exists the gym. If there is an active user activity it will end this activity (check-out). If there is not active user activity found one will be started (check-in).

It is important to note that the endpoint can only be accessed using a valid OAuth 2 access token belonging to a confidential client. For more information see the OAuth chapter of the wiki and check out the [official documentation](https://tools.ietf.org/html/rfc6749#section-4.4).

## Managing devices
To be able to use a device for authentiation in the gym the devices needs to be coupled to the user. The user's devices can be managed through various endpoints as described [here](http://docs.smartgym.apiary.io/#reference/devices/manage-devices). The device's MAC address should be unique and it's advised to give the device a descriptive name.