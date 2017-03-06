## Steps:

1. add activity to 'rapid prototype' under presentation
2. adding navbar entry to main activity page for prototyping

# Add activity to the 'RapidPrototype' directory 

# Adding a NavBar entry to the Main Activity Page:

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