# Rewind – System Specification

### 1.1. Initial Situation

Many people listen to music on Spotify every day, often for years. Every December, Spotify Wrapped shows them their top songs, artists and genres of the current year. Wrapped is shared widely on social media, which shows how much people want to see their own listening data.

But after a few weeks, Wrapped disappears again. How someone's music taste has changed over several years, which artists they stayed loyal to and which songs they forgot about, is not shown anywhere.

### 1.2. Current State

Today, a music fan who wants to know more about their listening habits does the following:

1. **Waiting for Wrapped:** Once a year in December, Spotify shows the top songs, artists and genres of the current year.
2. **Using third-party apps:** Some users connect apps like stats.fm or Last.fm to their Spotify account to see more statistics during the year.
3. **Paying for the full history:** To see statistics older than the last few months, stats.fm requires the paid Plus version and a one-time import of the Spotify data export.
4. **Starting from zero:** Last.fm only records plays from the moment the account is connected. Everything listened to before is missing.
5. **Reading raw data:** Spotify offers a data export (Extended Streaming History) with every play since the account was created. It comes as JSON files, which are not readable for normal users.

None of these options shows patterns like skipped songs, loyalty to artists or songs that came back after years.

### 1.3. Problem Statement

#### Problems

1. **Only one year at a time:**
   A user has listened to the same artist for five years. In Wrapped, this artist only appears as "Top Artist 2026". The user cannot see that this is the artist they have listened to most over all five years, or how many hours that was in total.

2. **Skipped songs stay unnoticed:**
   A user has a playlist with 200 songs. Some of them are skipped after a few seconds every time they come up, but the user never notices and the songs stay in the playlist. The data export contains how long every song was played, but nobody evaluates it.

3. **Old favourites are forgotten:**
   A song was played 150 times in 2022, then not once for three years. When it suddenly comes up again, the user has no way of seeing that this was once one of their favourite songs.

4. **No connection to life phases:**
   A user remembers that they listened to a lot of sad music during a stressful exam period, but cannot find out which songs it was, because no app connects the statistics with their own notes.

#### Why existing tools do not solve this

- **Spotify Wrapped:** Only once a year and only for the current year.
- **stats.fm:** Shows detailed rankings, but the full history is only available with the paid Plus version.
- **Last.fm:** Only knows the plays since the account was connected.
- **Spotify Web API:** Since 2024 and 2026, many endpoints are no longer available for new apps (e.g., audio features, recommendations, related artists), and development-mode apps are limited to 5 users.

### 1.4. Task Description

The application is a website where users upload their Spotify data export and explore their listening history across all years.

Users choose any time range (e.g., this year, the last 3 years or all time) and see their top songs, artists and genres with play count and real listening time. In addition, the app evaluates patterns: which songs are skipped regularly, which artists the user stays loyal to over years and which old songs have made a comeback.

The core features work only with the uploaded data export, so they do not depend on the limited Spotify Web API. The API is only used for login, genres and the current top lists. Recommendations for new music come from the Last.fm API.

Each song contains: title, artist, album, play count, total listening time, skip rate, first and last time played. Each artist contains: name, genres, play count, total listening time and loyalty score.

#### 1.4.1. Functional Requirements

<!-- TODO: add use case diagram -->

![Use Case Diagram](images/use-case-diagram.png)

The music fan is the only user role of the system. They upload their data export and explore their statistics.

The use cases are sorted by priority. Priority and effort both range from 1 to 10 (priority 10 = most important, effort 10 = most work). Use cases with priority 5 or higher form the first version.

- **UC1 – View top songs and artists** *(Priority 10, Effort 4):* The user sees a ranking of the top songs and top artists in the selected time range, each with play count and total listening time (e.g., "312 plays, 17 h 40 min").
- **UC2 – Upload data export** *(Priority 10, Effort 6):* The user uploads the JSON files of their Extended Streaming History. The app shows the progress and how many plays were imported, e.g., "84,213 plays from 2019 to 2026 imported".
- **UC3 – Choose time range** *(Priority 9, Effort 3):* The user selects a time range, e.g., "2024", "last 3 years" or "all time". All statistics update to this range.
- **UC4 – Follow the export guide** *(Priority 8, Effort 2):* Before the first upload, the user sees a step-by-step guide on how to request the Extended Streaming History in the Spotify privacy settings and that it can take up to 30 days.
- **UC5 – View overview** *(Priority 8, Effort 3):* After the import, the user sees key numbers for the selected time range at a glance, e.g., "1,240 hours listened, 3,812 different songs, 641 artists".
- **UC6 – View skip analysis** *(Priority 7, Effort 3):* The user sees a list of songs they skip most often, with skip rate (e.g., "skipped 41 of 50 times"). A play counts as skipped if it lasted less than 30 seconds.
- **UC7 – Upload a newer export** *(Priority 7, Effort 4):* The user uploads a newer export later. Only new plays are added, plays that already exist are not counted twice.
- **UC8 – View song or artist details** *(Priority 7, Effort 5):* By clicking on a song or artist, a page opens with play count and listening time over time as a chart, plus first and last time played.
- **UC9 – Search songs and artists** *(Priority 6, Effort 3):* The user searches for a song or artist by name and opens its details, even if it is not in the top list.
- **UC10 – View loyalty score** *(Priority 6, Effort 4):* The user sees which artists they have listened to over many years and which were only a short hype, e.g., "in your top 20 for 6 of 7 years".
- **UC11 – View comeback songs** *(Priority 6, Effort 4):* The user sees songs that they played often in the past, then not for at least 12 months, and are now playing again.
- **UC12 – Delete my data** *(Priority 5, Effort 2):* The user deletes their uploaded data and account at any time.
- **UC13 – View top genres** *(Priority 5, Effort 6):* The user sees their top genres as a chart. Genres are loaded per artist from the Spotify Web API and cached.
- **UC14 – View listening clock** *(Priority 4, Effort 3):* The user sees at which time of day and on which weekdays they listen most, e.g., "most active on Friday evenings".
- **UC15 – Compare two years** *(Priority 4, Effort 4):* The user compares two years side by side, e.g., 2024 and 2026.
- **UC16 – Add notes to listening phases** *(Priority 3, Effort 5):* The user adds a note to a time range, e.g., "Summer 2025, Matura stress", and sees which music belongs to it.
- **UC17 – Share as image** *(Priority 3, Effort 5):* The user exports their top songs or artists of a time range as an image in a Wrapped-like style to share it on social media.
- **UC18 – Get recommendations** *(Priority 2, Effort 7):* The user gets suggestions for new songs, artists and genres from the Last.fm API.

#### 1.4.2. Non-Functional Requirements

- **Usability:** The top songs of any time range can be found with a maximum of 3 clicks. Uploading the data export is explained step by step, including how to request it from Spotify.
- **Performance:** Statistics for any time range load in less than 1 second. Importing a data export with 100,000 plays takes less than 1 minute.
- **Robustness:** Invalid files (e.g., a wrong JSON file or the basic instead of the extended export) are detected and shown as an error message.
- **Reliability:** If the Spotify or Last.fm API is unavailable, all statistics from the data export are still shown. Only genres and recommendations are missing.
- **Security:** The listening history is private and only visible to its owner. The Spotify client secret and API keys are only stored on the server. All communication via HTTPS.
- **Legal Constraints:** GDPR for the uploaded listening data (including the right to delete it), Spotify Developer Terms (e.g., "Spotify" is not used in the app name), terms of use of the Last.fm API.

#### 1.4.3. UI Screenshot

<!-- TODO: add mockup -->

### 1.5. Objectives

- **Look back any time:** A user sees their top songs and artists of any time range in under 1 minute after uploading the export, without waiting for Wrapped.
- **See the whole history:** All plays since the Spotify account was created are included, not only the last year.
- **Discover patterns:** The user finds songs they always skip, artists they stayed loyal to and songs that came back, which no ranking shows.
- **Free of charge:** The full history can be evaluated without a paid subscription.

### 1.6. Quantity Structure

The following numbers are rough estimates for the first version, not fixed goals:

- **Plays per user:** tens of thousands to a few hundred thousand, depending on how long and how much the user listens.
- **Songs and artists:** a few thousand different songs and a few hundred artists per user.
- **Genres:** loaded once per artist from the Spotify Web API and then cached.
- **Users:** a maximum of 5 at the same time, because the Spotify development mode is limited to 5 users.

### 1.7. Framework Conditions

- **Budget:** €0 – only free APIs and open-source software. A Spotify Premium account is needed for the Spotify development mode.
- **Technologies:**

| Platform | Technology Stack | Environment |
|---|---|---|
| **Web** | TypeScript, Angular, Chart.js or ECharts | IntelliJ IDEA / WebStorm |
| **Backend** | Java, Quarkus, PostgreSQL | IntelliJ IDEA |

- **Login:** Users log in with their Spotify account (OAuth), so that each user only sees their own data. No separate password is stored.
- **External APIs:** Spotify Web API (login, genres, current top lists), Last.fm API (recommendations, later phase).
- **Know-how:** Java, TypeScript, Angular, Quarkus and SQL from school. Data analysis and recommendation logic have to be learned.
