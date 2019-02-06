Oboe's operation centers around an Oboe object, which serves as the application's "model." It holds the SubscriptionManager, repository objects, and any extra helper objects for specific tasks, like Downloader or FeedUpdater. The Oboe object "owns" the components of the application, as well as the main window. 

The OboeMainWindow is the primary interface for the user. It exposes the functionality of (essentially) liboboe. It has little tab-pages for listing subscriptions, new episodes, playback, etc. 

Wherever possible and reasonable, objects must take their dependencies from whoever created them. 