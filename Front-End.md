# High-level architecture:
* FOCUS is built with [React](https://reactjs.org/). v16.14.0 is used for compatibility with the Enzyme testing library.  
* [Material UI](https://material-ui.com/) (core and icon) and [Font Awesome](https://fontawesome.com/) are used for the application look and feel.  
* [use-persisted-state](https://github.com/donavon/use-persisted-state) library is used to store data when an API endpoint is not yet available.

# Styling
[SCSS module](https://css-tricks.com/css-modules-part-1-need/) files are used for styling. That is, `style.module.scss` files are included within each component folder.

## Displaying widgets correctly

Widgets are currently laid out in a flex container. (Ideally, this would be replaced with a [CSS Grid](https://css-tricks.com/snippets/css/complete-guide-grid/) solution for better alignment with incomplete rows.) Each widget is contained within a styled div that enforces a width of 340px.

```
<div className={styles.widget}>
    <WidgetName />
</div>
```

Accordingly, widgets should not attempt to make any assumptions about their sizing, but instead size themselves to `width: 100%;`, thus deferring to the parent container.

# High-Level Structure
(see [Coding Conventions](https://github.com/SE701Group2/daily-focus/wiki/Coding-Conventions) for more details on how to comply with this file structure)
```
src
--- App
--- components
--- images
--- pages
--- index.js
--- style.css
```

## App
`App` component defines the app routes:  
`/` and `/signup` paths show the `LandingPage`  
`/login` path shows the `LoginPage`  
`/home` path shows the `HomePage`

## pages

`LandingPage` is where the user can signup (*note, not currently linked to backend so redirects to home page*) or redirect to the login page  
`LoginPage` is where the user can login with their credentials  
`HomePage` shows the main application contents  

## components

### Structural Components
#### Header
`Header` component is shown on the `HomePage`. It contains the `DateTime`, `SearchBar`, and `SelectWidgetsModal`.

#### Body
`Body` component is shown on the `HomePage`. When empty, it contains the `SelectWidgetsModel`. Otherwise, it contains the selected Core Widget Components. 

### Core Widget Components: 

#### CalendarWidget:

The aim of the `CalendarWidget` is to allow the user to keep track of the present day, week, month, or year. It allows the user to create, update, and delete events. 

The calendar widget is implemented using the [React-Calendar package](https://www.npmjs.com/package/react-calendar). 

The widget has three components; the first component is the month view. The second component is the event list which will list the events of a selected day (current day by default) underneath the month view. The third component is where users can add new events to the selected day.

<img src="https://i.imgur.com/c0v6c98.png" width="200">

#### QuoteOfTheDayWidget:

The aim of the "QuoteOfTheDayWidget" is to show the user entertaining/inspirational/knowledgeable quotes. The widget also allows the user to change the categories of quotes that the user gets.

The "QuoteOfTheDayWidget" utilizes the following APIs in order to get the quotes needed.

- Kanye West: https://api.kanye.rest
- Inspirational: https://type.fit/api/quotes</li>
- Programming: http://quotes.stormconsultancy.co.uk/random.json</li>
- Taylor Swift: https://api.taylor.rest/
- Anime: https://animechan.vercel.app/api/random
<br/>
The "QuoteOfTheDayWidget" has three components; the first is the "SwitchCategory" component which allows the user to switch the category of the quote shown. The second component is the "QuoteContent" component which displays the quote and the author to the user. The third component is the "QuoteOfTheDay" component which holds the "SwitchCategory" component and the "QuoteContent" component together.
<br/>
<img src="https://images-ext-1.discordapp.net/external/XtqzeFFmrPxDVWhh5RirU9G6GgKhuAh4zy0Ug8dg56k/https/i.imgur.com/3acyVlt.png" width="200">


#### ToDoList:
The `ToDoList` component has two views: `UpcomingToDO` and `TodaysToDo`. The items that appear on each list depend on the date that was set for the todo item when it was created.
Todolist items are stored in local storage with the key `"todoList"`
Accumulated Task Points for use in the plant game are stored in local storage with the key `"taskPoints"`. Task points increment when a to do list item is checked off, and decrement to a minimum of 0 when one is unchecked.

<img src="https://i.imgur.com/hViwOyb.png" width="200">

#### PlantButton
On click, the `PlantButton` will open the `PlantTreesModal`. This modal contains a `ControlButton` (a watering can that can be clicked), a `Plant` (an image showing a different state of growth depending on the player's progress), and `UserFeedback` - a progress bar and a message to the user. On click of the watering can, a task point is spent and the progress will increment by 1.
Plant growing progress is stored in local storage with the key `"progress"`. Task points are decrement to a minimum of 0 when the watering can is clicked.

<img src="https://imgur.com/cr1yKIo.jpg" width="50"> <img src="https://imgur.com/JWgAgYa.jpg" width="300">

#### Timer
On click of Start, the timer will start counting up. On click of Stop, the count will pause. The current progress of the timer is stored in local state so it will reset on page refresh.  
<img src="https://imgur.com/DfpnDZA.jpg" width="300">

#### Weather:
The `Weather` component contains three parts: the current weather situation, 6-hour weather forecast and 5-days weather forecast. It calls on an external Weather API (OpenWeatherMap: https://openweathermap.org/) to display the weather of the user's current location. If the user does not allow the website access to their location, then the weather widget will default to displaying the weather in Auckland, New Zealand.

<img src="https://user-images.githubusercontent.com/55303960/112423628-e36bc100-8d97-11eb-9aee-ab856f0482c9.jpg" width="200">

#### Fact of the Day:
When the component is added, the fact of the day will display today's fact. Additionally, there is a button to generate a random fact. This component uses the Fact API (Random Useless Fact: https://uselessfacts.jsph.pl/) to generate today's fact and random facts.

<img src="https://imgur.com/kJ7hLBg.jpg" width="300">

#### Spotify Player:
If the user has a premium Spotify account, they can login through this widget and play music. However, it is not a web player and needs its own instance of Spotify running (e.g Spotify for Desktop or Spotify app on mobile). The default music is from the public playlist "[lofi hip hop music - beats to relax/study to](https://open.spotify.com/user/chilledcow/playlist/0vvXsWCC9xrXsKd4FyS8kM)", but the user can select their own playlist in their Spotify instance if the user wishes. This widget uses the [Spotify Web API](https://developer.spotify.com/documentation/web-api/).

<img src="https://i.imgur.com/ECMWkg3.png" width="300">

#### News Widget:
The News Widget will display 20 headlines in a scrollable window. The headlines can be filtered by topics such as sport, technology, business, health, or entertainment using a drop down selection. Headlines can also be filtered by either New Zealand, Australian, US news sources. Each headline is a link to the original article.
News headlines are generated using the [News API](https://newsapi.org/).

<img src="https://cdn.discordapp.com/attachments/826690685238247434/830743882160406568/unknown.png" width="300">

### Other Components: 

#### DateTime
The `DateTime` component shows the date in the format of `hh:mm AM/PM | day date month` . The `setTimeout` method is used so that every minute the component will rerender and fetch the new time. DateTime component was created as a React functional component.  

<img src="https://imgur.com/xmNWxx0.jpg" width="200">

#### SearchBar
The `SearchBar` component allows the user to perform a Google search. It is a Material UI InputBase component with an IconButton. On click, a search query will be sent to `www.google.co.nz/search` with the contents of the input box, which opens in a new tab.  

<img src="https://imgur.com/mxnPeBV.jpg" width="500">

#### SelectWidgetsModal

Selected widgets are stored in local storage with the key `"selectedWidgets"`  

<img src="https://imgur.com/BfI06PK.jpg" width="100"> <img src="https://imgur.com/jmUnsGC.jpg" width="200">
