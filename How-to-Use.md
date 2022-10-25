There are many features in Radarr Assistant. Scroll down to see what they are and how to use them.

# Header
![image](https://user-images.githubusercontent.com/9450183/193673992-c4cfa521-67c5-4a19-8178-e10aebe58030.png)

When you first open Radarr Assistant, you'll be presented with the header. 

The header consists of:
- [Version link](#version-link)
- [Report Issue link](#report-issue-link)
- 'Movie Search' title
- and the [Search Box](#search-box)

Once you submit a search, the following [Share icon](#share-icon) will appear to the right of the search box:

![image](https://user-images.githubusercontent.com/9450183/193678957-2196cee9-ce75-4312-96cd-7017c3d95d80.png)

The header will always be at the top of the screen even when scrolling. Search results will disappear behind the header so that the search box is always available on the screen.

## Version Link
The version number will change as new releases are published on GitHub. The application automatically checks for new versions each time the page is opened, and it will update itself if a new release is found. 

Clicking on the version number will take you to the [GitHub release page](https://github.com/dynamiccookies/Radarr-Assistant/releases), which includes notes about what has been added, changed, or removed in the release.

## Report Issue Link
Use the Report Issue link to submit any issues you've noticed in Radarr Assistant or to request any new features you'd like to have added.

Clicking on the Report Issue link will open the following form where you can enter the subject of your issue or feature request and a detailed description. When you click Submit, the form contents will be entered as an [Issue in the GitHub repository](https://github.com/dynamiccookies/Radarr-Assistant/issues).

![image](https://user-images.githubusercontent.com/9450183/193676712-16d9bae9-6742-40fe-abce-0c2cddd2e89d.png)

## Search Box
The search box is where you can enter one or more words to search for a movie title. When you first load the page, your cursor should already be in the search box. However, if it's not, you can either click in the search box, or you can use the shortcut key `Alt + M` to bring it into focus.

Click the magnifying glass icon or press Enter on the keyboard to submit your search.

![image](https://user-images.githubusercontent.com/9450183/193679247-128718a2-4d88-4ce0-ad81-0a1c7b09860f.png)

## Share Icon
One unique feature of Radarr Assistant is the ability to share a search with someone else. 

If you have a specific search term or phrase you'd like to share with someone, you can click the Share icon:

![image](https://user-images.githubusercontent.com/9450183/193680449-6eef851b-52d7-4cd4-bbbc-4cceb4f06e93.png)

and a popup will appear with a link for you to copy and share with someone:

![image](https://user-images.githubusercontent.com/9450183/188688225-1bec6152-c893-44fd-80d2-e84b6b57efb7.png)

When that link is used, the page will automatically load the search term and show the results.


# Movie Results

![image](https://user-images.githubusercontent.com/9450183/193681461-d3124acb-54f4-4bec-8540-6160c8bec682.png)

Once a search is submitted, movie results will be shown in individual tiles. 

Each tile will show the following items:
- Green Checkmark (if movie exists in library)
- Title & Release Year
- Poster Image
- [Release Date](#release-date) (if in the future)
- Runtime (if greater than 0, shown in 1h 23m format)
- [Rating](#rating) (shown out of 5 stars)
- [Logo Links](#logo-links)
- [Movie Button](#movie-button)
- [Plot](#plot)

## Release Date
When a movie exists in the Internet Movie Database (IMDb) or The Movie Database (TMDB) but has not yet been released, the release date will appear under the movie poster. 

If the release date is less than 90 days away, hovering over the release date (not available on mobile) will show the number of days remaining.

![image](https://user-images.githubusercontent.com/9450183/193698838-d6da9d57-3857-4363-ad20-e1e586c7f9c4.png)

## Rating
If a movie has a rating, it will be shown as 5 stars partially filled in to represent the rating. 

Hover over the stars (not available on mobile) to see the exact rating and the total number of votes used to calculate the rating.

![image](https://user-images.githubusercontent.com/9450183/193699473-46527daf-b78b-4f32-95f7-b4c9873f1124.png)

## Logo Links
![image](https://user-images.githubusercontent.com/9450183/193699649-b747dc6b-c99e-4f28-a32b-6931c3151683.png)

Each movie may show up to four logos:
* Plex
* Internet Movie Database (IMDb)
* The Movie Database (TMDB)
* YouTube

### Plex
If the movie exists in the Radarr library, the Plex logo will be shown with a link to the Plex webpage using the same search term. 

This will require the user to have access to the Plex server. If they do not, they will not have access to view the Plex server results.

### IMDb
The IMDb logo will always be shown and will link to the movie on their site.

### TMDB
The TMDB logo will always be shown and will link to the movie on their site.

### YouTube
If the movie has an official trailer on YouTube, the YouTube logo will be show with a link directly to the trailer.

## Movie Button
One of three possible buttons will appear:

![image](https://user-images.githubusercontent.com/9450183/193700860-9d4707b8-c706-4996-a17c-2857ca224239.png)

- Add Movie
  - Used to add a new movie to the server

![image](https://user-images.githubusercontent.com/9450183/193700887-d487e423-8284-4d4d-a5d3-458d68e8e3f9.png)

- Searching for Movie
  - Disabled - Cursor disappears when hovered over
  - Notifies the user that the movie is already in the server queue

![image](https://user-images.githubusercontent.com/9450183/193700928-e19aa36f-66d1-4ddd-9ffb-d5c08fd24605.png)

- Re-Add Movie
  - Used to re-add a movie that already exists on the server but needs to be replaced

## Plot
The movie description/plot takes up the remaining space in the tile. The amount of remaining space will vary based on the number of lines the movie title takes up. When the plot is too long for the remaining space, it is truncated with an ellipsis (...), but the full plot text can still be viewed.

Clicking on the plot will open a popup with the full movie description.

![image](https://user-images.githubusercontent.com/9450183/193698027-e4c0bada-7f40-4dfc-b228-070d54fc9284.png)

