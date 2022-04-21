## Frontend Routes

### Logged Out
+ `/login`
  + `LoginForm`
+ `/signup`
  + `SignUpForm`

### Logged In
+ `/users/:userId`
  + `UserComponent`
     + `UserBio`

### Either Logged In or Out
+ `/`
  + `Splash`
  + `Search Bar`
  + `SignUp`
  + `Login`
+ `/trails/:trailId`
  + `TrailHeaderPhoto`
  + `TrailIconBar`
  + `TrailContent`
    + `Description`
    + `Characteristics (length, elevation_gain, route_type)`
    + `Tags`
  + `Sidebar`
    + `Minimap`
    + `NearbyTrails`
  + `ReviewIndex`
      + `ReviewIndexItem`
+ `/parks/:parkId`
  + `ParkPhotoSlider`
  + `ParkComponent`
    + `ParkDescription`
    + `ParkMap`
    + `IconBar`
    + `ParkInformation`
    + `TopTrails`
      + `TrailListItem`
+ `/trails/:id/photos`
  + `TrailPhotoGrid`
  + `TrailPhotoSwipe`