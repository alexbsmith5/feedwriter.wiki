<a id="tags"></a>

# Tags

The information about the show and episodes of a podcast is transmitted with RSS feeds which use XML. The information in an XML document is found and created in it’s tags. For podcast players, there are tags that are required, recommended and situational. For the required tags, they must be present to pass each players feed validation process. For recommended and situational tags, they are not necessarily required, but they can be important depending on the situation.

<a id="required-tags"></a>

## Required Tags

The following tags must be present in order to pass validation. If these tags are missing, the show will fail validation, and not be added to the podcast player’s catalog.

<a id="channel-tags"></a>

### Channel Tags

The following commands specified below must be called to be validated.

> * [`link_feed()`](./PodcastFeed Class.md#feedwriter.podcast_feed.PodcastFeed.link_feed)
> * [`title()`](./Feed Class.md#feedwriter.feed.Feed.title)
> * [`description()`](./Feed Class.md#feedwriter.feed.Feed.description)
> * [`image()`](./PodcastFeed Class.md#feedwriter.podcast_feed.PodcastFeed.image)
> * [`language()`](./Feed Class.md#feedwriter.feed.Feed.language)
> * [`category()`](./PodcastFeed Class.md#feedwriter.podcast_feed.PodcastFeed.category)
> * [`explicit()`](./PodcastFeed Class.md#feedwriter.podcast_feed.PodcastFeed.explicit)
> * [`link()`](./Feed Class.md#feedwriter.feed.Feed.link)

<a id="episode-tags"></a>

### Episode Tags

For every single post they must contain the following tags to be validated.

To add the tags, the following commands can be run by themselves, defaulting to the last created post or passing the index. Another option is to run the `new_post()` function and pass in the corresponding kwargs.

> * [`item_title()`](./Feed Class.md#feedwriter.feed.Feed.item_title)
> * [`item_enclosure()`](./Feed Class.md#feedwriter.feed.Feed.item_enclosure)
> * [`item_guid()`](./Feed Class.md#feedwriter.feed.Feed.item_guid)

<a id="recommended-tags"></a>

## Recommended Tags

While these tags are not required to pass feed validation, they can provide helpful information to users.

<a id="id1"></a>

### Channel Tags

> * [`guid()`](./PodcastFeed Class.md#feedwriter.podcast_feed.PodcastFeed.guid)
> * [`author()`](./PodcastFeed Class.md#feedwriter.podcast_feed.PodcastFeed.author)

<a id="id2"></a>

### Episode Tags

> * [`item_date()`](./Feed Class.md#feedwriter.feed.Feed.item_date)
> * [`item_description()`](./Feed Class.md#feedwriter.feed.Feed.item_description)
> * [`item_duration()`](./PodcastFeed Class.md#feedwriter.podcast_feed.PodcastFeed.item_duration)
> * [`item_link()`](./Feed Class.md#feedwriter.feed.Feed.item_link)
> * [`item_image()`](./PodcastFeed Class.md#feedwriter.podcast_feed.PodcastFeed.item_image)
> * [`item_explicit()`](./PodcastFeed Class.md#feedwriter.podcast_feed.PodcastFeed.item_explicit)

<a id="situational-tags"></a>

## Situational Tags

Just like recommended tags, these tags are not necessarily required but they can be useful in certain situations.

<a id="id3"></a>

### Channel Tags

> * [`itunes_title()`](./PodcastFeed Class.md#feedwriter.podcast_feed.PodcastFeed.itunes_title)
> * [`type()`](./PodcastFeed Class.md#feedwriter.podcast_feed.PodcastFeed.type)
> * [`copyright()`](./Feed Class.md#feedwriter.feed.Feed.copyright)
> * [`feed_url_new()`](./PodcastFeed Class.md#feedwriter.podcast_feed.PodcastFeed.feed_url_new)
> * [`block()`](./PodcastFeed Class.md#feedwriter.podcast_feed.PodcastFeed.block)
> * [`complete()`](./PodcastFeed Class.md#feedwriter.podcast_feed.PodcastFeed.complete)
> * [`verify()`](./PodcastFeed Class.md#feedwriter.podcast_feed.PodcastFeed.verify)
> * [`funding()`](./PodcastFeed Class.md#feedwriter.podcast_feed.PodcastFeed.funding)
> * [`generator()`](./Feed Class.md#feedwriter.feed.Feed.generator)

<a id="id4"></a>

### Episode Tags

> * [`item_itunes_title()`](./PodcastFeed Class.md#feedwriter.podcast_feed.PodcastFeed.item_itunes_title)
> * [`item_episode()`](./PodcastFeed Class.md#feedwriter.podcast_feed.PodcastFeed.item_episode)
> * [`item_season()`](./PodcastFeed Class.md#feedwriter.podcast_feed.PodcastFeed.item_season)
> * [`item_type()`](./PodcastFeed Class.md#feedwriter.podcast_feed.PodcastFeed.item_type)
> * [`item_chapters()`](./PodcastFeed Class.md#feedwriter.podcast_feed.PodcastFeed.item_chapters)
> * [`item_transcript()`](./PodcastFeed Class.md#feedwriter.podcast_feed.PodcastFeed.item_transcript)
> * [`item_block()`](./PodcastFeed Class.md#feedwriter.podcast_feed.PodcastFeed.item_block)
