* Better management of downloads i.e. limiting download rates and the number of concurrent downloads
* Reorganizing structure so that PlaybackQueue takes a QMediaPlayer?
* Mapping out signals and simplifying relationships between objects
* Smarter database storage, or using a real ORM sort of thing
* Fixing memory leaks, esp. in Podcast/PodcastItem
* Smarter user interactions (auto-downloading, streaming(?), etc)
* Startup/teardown code (set up database, make local database, etc)
    - Make sure the OboePodcastPlayer directory exists in .local/share
    - Move database to that directory and all disk data there
    - Give option to delete all local data
* Move database code out to a thread to background it