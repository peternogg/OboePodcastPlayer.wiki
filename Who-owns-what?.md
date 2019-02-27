To ensure that objects are properly cleaned up when they are no longer necessary, it's important to define what objects "own" other objects. 

The general outline is that, if an object A requires another object B to access some interface (like the network or a database), then OboeWindow should create and own both A and B. If an object C is responsible for producing objects of type D, then C should own all instances of D unless ownership is intended to be transferred.

For example, OboeWindow owns the SubscriptionManager because nobody else does, and SubscriptionManager owns all instances of Podcast in the application. SubscriptionManager requires a DownloadManager to perform downloads, and DownloadManager requires a QNetworkAccessManager to actually fetch data. So, OboeWindow should own all three and compose them as necessary.

As a special case, the database access layer (class forthcoming) has to own and create its database connection. QSqlConnections require that they are only used in the thread they are created in, and the database access layer will be packaged into a QThread subclass.

## Classes, and who is responsible for them
This table summarizes the classes in Oboe, who owns them, and who requires them. "Requires" means "is necessary for operation" or "is aggregated by." Objects which are used on occasion (OboeWindow occasionally fetches PodcastItems) are not "required."

|Class Name|Owned By|Required By|
|----------|--------|-----------|
|DownloadManager|OboeWindow|SubscriptionManager|
|ItemDownload|DownloadManager|SubscriptionManager, OboeWindow?|
|OboeWindow|main|None
|Podcast|SubscriptionManager|SubscriptionManager|
|PodcastItem|Podcast|ItemDownload, SubscriptionManager, EpisodeModel|
|Repository|OboeWindow|SubscriptionManager|
|SubscriptionManager|OboeWindow|OboeWindow|
|QNetworkAccessManager|OboeWindow|DownloadManager|
|QSqlDatabase|Repository|Repository|