# Android Runtime Permissions Notes:

This is something which was recently added in Marshmallow, and is necessary for many (but not all) permissions added to the Android Manifest.

Below are high-level notes on how "requestGpsLocation()" -- which requires user's ACCESS_FINE_LOCATION permission -- was implemented in the FoodMap activity:

## Steps:

1. put the action(s) which require permissions into a method call, e.g. "requestGpsLocation()"

2. make a wrapper for "requestGpsLocation" that will ask permission e.g. "requestGpsLocationWrapper()"

3. construct 'if-else' in  wrapper
  ii. if permissions were  granted previously, just call the "requestGpsLocation()"   
  i.  else if the permissions aren't granted, request permissions

4. override the  permissions check callback, and check the user input to see if permissions granted, if so invoke the "requestGpsLocation()"

5. add annotation 

`@SuppressWarnings({"MissingPermission"})`

above the "requestGpsLocation()" method as permissions are now added in their entirety, and we can safely suppress the missing-permissions-check warning.

## Sources:

- Google Example of how to add runtime permissions:
https://github.com/googlesamples/android-RuntimePermissions/blob/master/Application/src/main/java/com/example/android/system/runtimepermissions/PermissionUtil.java

- StackOverflow link with @SuppressWarnings annotation discussion:
http://stackoverflow.com/questions/35124794/android-studio-remove-security-exception-warning

