# High-level architecture:
FOCUS is a React application.

## Structure
![FOCUS homepage structure](https://imgur.com/6lLTRJa.jpg)

The homepage is made up of a header and a body.
The body component holds the widget components.
The header component holds the logo, the date and time, a search bar, a button to add widgets, and a profile button.

# Expected Deliverables and Tasks
dunno what goes in here aye

# Actual Integration
## Core Widget Components: 
### 1. Calendar widget:

The aim of the calendar widget is to allow the user to keep track of the present day, week, month, or year. It allows the user to create, update, and delete events. 

The calendar widget is implemented using the [React-Calendar package](https://www.npmjs.com/package/react-calendar). 

The widget has two components; the first component is the month view, the second component is the event list which will appear under the calendar view when a day is selected.

![2](https://user-images.githubusercontent.com/33562132/111063605-83ae2400-8514-11eb-9ea8-328bcc135218.PNG) (to be updated)

### 2. To-do list:

### 3.  Weather widget:

## Header Components: 

### 1. Searchbar

### 2. Date/Time 
The DateTime component shows the date in the format of "hh:mm AM/PM | day date month" . The setTimeout method is used so that every minute the component will rerender and fetch the new time. DateTime component was created using the function component of React. 

