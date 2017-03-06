## Steps:

1. add activity to 'rapid prototype' under presentation
2. adding navbar entry to main activity page for prototyping

### Add activity to the 'RapidPrototype' directory 


### Adding a NavBar entry to the Main Activity Page:

#### Step 1 of 2: Add entry to:

`activity_main_drawer.xml` in the layout folder

```xml
<?xml version="1.0" encoding="utf-8"?>
<menu xmlns:android="http://schemas.android.com/apk/res/android">

    <group android:checkableBehavior="single">
        <item
            android:id="@+id/nav_profile"
            android:icon="@drawable/ic_person_white"
            android:title="Profile"/>
        <item
            android:id="@+id/nav_coordinator"
            android:icon="@drawable/ic_menu_gallery"
            android:title="Coordinator mode"/>
        <item
            android:id="@+id/nav_driver"
            android:icon="@drawable/ic_menu_slideshow"
            android:title="Driver mode"/>
        <item
            android:id="@+id/nav_foodmap"
            android:icon="@android:drawable/ic_menu_mapmode"
            android:title="foodMap"/>
        <!--<item-->
            <!--android:id="@+id/nav_manage"-->
            <!--android:icon="@drawable/ic_menu_manage"-->
            <!--android:title="Tools"/>-->
        <item
            android:id="@+id/nav_sign_out"
            android:icon="@android:drawable/ic_menu_set_as"
            android:title="Sign out"/>
    </group>

</menu>
```

#### Step 2 of 2: add activity intent to `MainActivity.java`

```java
public boolean onNavigationItemSelected(MenuItem item) {
        // Handle navigation view item clicks here.
        int id = item.getItemId();

        if (id == R.id.nav_profile) {
            goToDetailItemActivity();
        } else if (id == R.id.nav_coordinator) {

        } else if (id == R.id.nav_driver) {
            Intent intent = new Intent(this, FoodMap.class);
            startActivity(intent);

        } else if (id == R.id.donor) {
            Intent intent = new Intent(this, FoodMap.class);
            startActivity(intent);

        } else if (id == R.id.nav_foodmap) {
            Intent intent = new Intent(this, FoodMap.class);
            startActivity(intent);

        } else if (id == R.id.nav_sign_out) {
            mPresenter.signOut();
        }

        DrawerLayout drawer = (DrawerLayout) findViewById(R.id.drawer_layout);
        drawer.closeDrawer(GravityCompat.START);
        return true;
    }
```
