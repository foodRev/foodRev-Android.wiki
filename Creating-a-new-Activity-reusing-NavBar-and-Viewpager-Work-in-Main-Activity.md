## Motivation

You want a landing page with recycler view without needing to re-create the wheel.

# Steps

1. copy-pasta the MainActivity App.
2. rename all instances of MainActivity to your class name
3. if saving in a different path, change the package (top of file)
4. add dummy content via copy pasta for your custom tabs
5. add to switch case in ItemFragment.java
6. copy and mod menu/activity_main_drawer.xml
7. copy and mode layout/activity_main.xml to point to your new drawer
8. change main layout file in your copy-pasta of the MainActivity to point to your modded activity_main.xml layout file