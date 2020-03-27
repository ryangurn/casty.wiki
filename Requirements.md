# Requirements
## Author
Ryan Gurnick (ryangurnick@gmail.com)

## Quick links
* [Revision History (this page)](https://github.com/ryangurn/casty/wiki/Requirements/_history)

## Concept of Operations
### Current Situation

Most major podcast distribution channels (eg: iTunes, Spotify) require the generation of specific assets that they will use to collect metadata and locations of podcasts used by their application. In most cases, these sets of files are in the XML form that is specific to the RSS standard, these standards are remarkably specific and take a large amount of time and resources to generate. 

* [iTunes Podcast Specification](https://help.apple.com/itc/podcasts_connect/#/itcb54353390)
* [Google Podcast Specification](https://support.google.com/googleplay/podcasts/answer/6260341)
* [Spotify Podcast Specification V1.5](https://podcasters.spotify.com/terms/Spotify_Podcast_Delivery_Specification_v1.5.pdf)
* [Spotify Podcast Specification V1.6](https://podcasters.spotify.com/terms/Spotify_Podcast_Delivery_Specification_v1.6.pdf)

At this present time there are various different ways to deal with publishing podcasts, none of which are optimal. Let's break each of them down and attempt to gain additional context.
* **Manually Generate RSS Files:** Some organizations will assign people who understand enough about the specific RSS podcast standard needed and request that they generate static assets that can be updated by hand if needed. These generated assets along with the audio itself will be hosted and linked up to the podcast distribution channel.

* **Use an aggregator:** There are a variety of podcast content aggregators that are supported by each podcast distribution channels. These companies and organizations will handle the process provided that information about each podcast is provided along with the audio itself. Here are some helpful resources provided by the podcast distribution channels: [iTunes Connect Aggregators](https://itunespartner.apple.com/en/podcasts/partnersearch) & [Spotify Aggregators](https://podcasters.spotify.com/faq#how-do-i-get-my-podcast-on-spotify)

* **Utilize an open-source generator:** There are some wonderful projects that use a wide range of technologies to help publish podcasts. Some of them have interfaces that are intended to make the process easier and others are merely a command-line interface. Depending on what is needed these can be wonderful however the feature sets are restricted by various years of legacy support. Over the years many of the podcast distribution channels have worked to improve their processes for publishing and viewing minimal statistics however the open source solutions have seemingly not met that challenge just yet. 

### Justification for a new system
In general previous procedures for publishing, podcasts require a huge amount of human hours for work that is able to be automated. Additionally, the technical solutions that are being used by current implementations need to be improved to allow for improved contribution accessibility. The idea behind this is to provide the same level of service that large organizations call normal, and made that service level less expensive and additionally open-source. 

### Operational Features
There are a wide variety of operational features that need to be supported to ensure the smooth operation of a podcast application, but more importantly, allow the teams that spend their time on developing wonderful content to focus on the **content**. Below is a list of both specific and general needs for an application that provides a fully featured ecosystem around podcasts. 

1. Multi-user support (This application should allow many people to use it at the same time without overlap)
2. Database usage (This application needs to store data in a non-file-based form.)
3. Generate assets for many podcasts within the same system (This should allow the team to generate more than one set of assets and all host them in the same place, additionally this would assist in providing a more complete idea of statistics overall for all podcasts.) 
4. Easy to expand (Applications change size all the time, allow for easy updates, improvements, and bug fixes in the long term)
5. Ensure maintainability (With the deployment of this application, each major version should aim to be supported for as long as possible by the development teams. This means that all features should be developed to work on any version. The idea is that all features will be backward and forward compatible throughout software versions for this application. 
6. Provide analytics data when possible to assist creative people in being creative. 

### Modes of Operation 
WIP

### Operational Scenarios
WIP