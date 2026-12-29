# NetflixClone

An iOS app that lists movies and shows, plays trailers and saves titles for later. I built it in March 2023 to practice UIKit without storyboards, following freeCodeCamp's [Netflix clone course](https://www.freecodecamp.org/news/learn-ios-development-by-building-a-netflix-clone/).

## What it does

- Home screen with rows for trending, popular, upcoming and top rated titles
- Search, with results as you type
- Title page with a trailer from YouTube
- Saved titles stored on the phone with Core Data, with delete

## Built with

Swift, UIKit, Core Data, [SDWebImage](https://github.com/SDWebImage/SDWebImage), the TMDB API and the YouTube Data API. Targets iOS 16.2.

## Run it

1. Open `NetflixClone.xcodeproj` in Xcode.
2. Get your own keys for TMDB and the YouTube Data API.
3. Put them in `NetflixClone/Managers/APICaller.swift`, and keep them out of any commit.
4. Build and run on a simulator.

A practice project, not connected to Netflix. This product uses the TMDB API but is not endorsed or certified by TMDB.
