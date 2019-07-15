## dev

Forthcoming.

This will eventually be the branch for the current development release, as soon as applicable.

## core
Shared code needed by all app versions, regardless of UI. Two things should be noted about this branch:

1) At present, it is essentially the same as [`db`](#db), as the database is currently the only resource that all app versions would need.

2) Keeping this separate from UI code is quickly becoming ridiculous, as it looks like Kivy is going to be the only UI for this app.

Because of these two factors, this branch may be deleted at some point in the near future.

## db
Code for the database components of the app.

## kivy
Code specific to the Kivy version of the UI. This will probably become [`dev`](#dev) at some point.

### kivy-*
Branches for developing individual features of the Kivy UI.

## abandoned-*
Now-derelict branches for features and projects that have been abandoned. They are being kept for historical purposes, and in case those projects are ever resumed.