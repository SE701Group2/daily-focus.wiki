Snapshots of completed Figma mockups can be found on the Hi-Fi Prototypes page.

The implementation of this system is accomplished using the [Material-UI](https://material-ui.com/) framework for React. For more detail on this, see the Frontend documentation.

# Logo

Talk about logo usage - when to use different colour variants, how much space/margin to leave around the logo, etc.

# Colours

List out our colour palette - hash codes and when to use colours in what places in the UI.

# Typography

Daily Focus uses Ropa Sans as its heading and body font.

```
Heading - Ropa Sans 36px
Body - Ropa Sans 24px
```

# Components

## Buttons

All buttons follow the same standard shape:

```
Height: 40px
Border radius: 50%
Box Shadow: 0px 4px 4px rgba(0, 0, 0, 0.25)
```

### Primary button

A primary button is used for the main action on a page - the use of our primary colour invites the user to that action. In most instances, there should only be one primary button within a given UI container (modal, window, etc) to avoid overwhelming the user.

```
Background colour: --primary-colour
Color: #ffffff
```

### Secondary button

A secondary button is used for secondary actions, such as cancelling an action or closing a modal dialog.

```
Background colour: #ffffff
Border: 1px solid --primary-colour
Color: #000000
```

## Icons

Daily Focus uses icons from [Font Awesome 5](https://fontawesome.com/).

## Modals

Modal dialogs are used when special interaction from the user is needed, overlaying on top of the existing UI. Clicking outside of the modal should dismiss it.

```
Background colour: #ffffff
Border radius: 25px
Box shadow: 2px 4px 31px 13px rgba(0, 0, 0, 0.1);
```