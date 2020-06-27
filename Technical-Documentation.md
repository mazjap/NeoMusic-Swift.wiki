Community Calendar iOS individual file explanation

## Quick Navigation
1. <a href="#viewControllers">View Controllers</a>
1. <a href="#views">Custom Views</a>
1. <a href="#modelControllers">Model Controllers</a>
1. <a href="#models">Models</a>
1. <a href="#helpers">Helpers</a>

<a name="viewControllers">

## View Controllers
<a name="homeViewController">

### HomeViewController.swift
First view that the user sees, contains stack view and allows user to connect Spotify, Apply Music, and SoundCloud. HomeViewController also contains and controlls an instance of <a href="#nowPlayingView">NowPlayingView</a>.

Purposes:
- Initial view controller
- Contains NowPlayingView instance
- Delegate of `SongOptionDelegate`
- Connect Apple Music Library

Known bugs, if any:
- N/A


## Custom Views
<a name="nowPlayingView">

### NowPlayingView.swift
Originally, the implementation of NowPlayingView was in the <a href="#homeViewController">HomeViewController</a>, but was moved to its own class for code cleanliness and readability. NowPlayingView offers an elegant, information-rich view that is dismissable as if the user would like to move around the app.

Purposes:
- Show currently playing song
- Minimize current song to not obstruct the view
- Maximize current song to retrieve info

Known bugs, if any:
- Minimize and Maximize animation not rendering

<a name="defaultView">

### DefaultView.swift
Custom UIView implementation that rounds all corners to make circles, has two shadows to produce neomorphic effect, and adds a small ring around views for beautiful effect.

// TODO: - Finish Custom Views

<a name="modelControllers">

## Model Controllers

<a name="controller">

### Controller.swift

// TODO: - Finish Model Controllers

<a name="xib">

### .xib

// TODO: - Finish .xib

<a name="models">

## Models

// TODO: - Finish Models

<a name="helpers">

## Helpers

// TODO: - Finish Helpers