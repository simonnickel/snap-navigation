# Close Open Modals on a Deeplink

`NavigationManager.navigate(to:)` keeps the modals that are already open and adds the ones of the route to them.

- With one modal open, a deeplink to a destination with one modal leads to two modals.
- With a modal open, a deeplink to a root destination changes the selection behind the modal, so the user does not see it.
- The modals of the route get the wrong elevation in their `Scene.Context`, since it is counted from the start of the route.

Drop the open modals before the route is set up, as `present(destination:style:)` does for `.select`. Check that SwiftUI presents the new modals when the old ones close at the same time. Add tests, for which the package needs a test target first.
