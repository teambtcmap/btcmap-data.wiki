# Introduction

[BTCMap.org](https://btcmap.org) uses an open source dataset provided by [OpenStreetMap](https://www.openstreetmap.org). If you are serious about supporting bitcoin adoption in your area, you should consider opening an OSM account and contributing to our mission to enable Bitcoiners to easily find places to spend sats anywhere on the planet.

# Copyright Notice

https://www.openstreetmap.org/copyright

> OSM contributors are reminded never to add data from any copyrighted sources (e.g. Google Maps or printed maps) without explicit permission from the copyright holders. 

# Noobs 🙂 

If you only want to add a few places and you aren't planning to maintain them, there is a [simple form](https://btcmap.org/add-location) you can fill and our community will add your data to the OSM database. Our resources are limited so try not to abuse that option.

If you want to verify information on an existing location there is also a [simple form](https://btcmap.org/verify-location) to do that.

You can learn more about OSM tagging in the [Beginners Guide](https://wiki.openstreetmap.org/wiki/Beginners%27_guide). We have also made a [walkthrough video](https://rumble.com/v1ldybp-how-to-create-an-entry-on-openstreetmap..html).

You can also slide into the [BTC Map Discord](https://discord.gg/wPqva83uzq) if you have any questions. You'll be editing like a Shadowy Supertagger in no time!

# Shadowy Supertaggers 🥷 

**Earn [badges](https://btcmap.org/badges), [sats](https://github.com/teambtcmap/btcmap-data/wiki/Lightning-Tips) and recognition on BTC Map for your contributions. Your efforts will be featured on our [Activity Feed](https://btcmap.org/activity), [Leaderboard](https://btcmap.org/leaderboard) and you will get your very own [Tagger Profile](https://btcmap.org/tagger/16971158) too!**

Once you have an OpenStreetMap account, you can use the [OSM iD web app](https://learnosm.org/en/beginner/id-editor/#the-id-editor) to edit the maps directly on [OpenStreetMap.org](https://www.openstreetmap.org/edit).

## Contributing

Add new or update existing locations directly as you see fit or help with the backlog of submissions from the Noob Form at one of the links below:

* [New locations ready for Shadowy Supertaggers](https://github.com/teambtcmap/btcmap-data/issues?q=is%3Aissue+is%3Aopen+sort%3Acreated-asc+label%3Alocation-submission+-label%3Aassigned+no%3Aassignee) 🆕

* [Verified locations ready for Shadowy Supertaggers](https://github.com/teambtcmap/btcmap-data/issues?q=is%3Aopen+is%3Aissue+label%3A%22verify-submission%22+-label%3Aassigned+no%3Aassignee) 📍

If you're a serious tagger, please consider joining the [Shadowy Supertagger Team](https://github.com/orgs/teambtcmap/teams/shadowy-supertaggers) on GitHub so you can manage issues. We also have a Supertagger [Discord](https://discord.gg/f88bzkDA4u) channel.

## Tagging Guidance

Please use the following guidance when editing locations:

### Physical Verification and Local Knowledge

Our main goal is to provide public with an accurate data and locals know best. Please try to prioritize things with close physical proximity to you. Make sure that you're relying on the most accurate data, such as:

- On-site survey.
- Direct phone/email/social media survey.
- Various online sources (be careful about [copyright infringement](https://www.openstreetmap.org/copyright/), not all online data is up for grabs! The official website of the merchant is usually the best online source.).

Relying on a place submission alone is strongly discouraged since it's just a hint from a random person we know nothing about, and we don't want any spam on vandalism in our data set.

### Points, not Ways

Please tag _points_ and not _ways_. If ways already exist, do not create any additional points and tag the existing ways instead.

### Required Tags

`currency:XBT=yes` - This denotes the Bitcoin *currency* **is** generally accepted, but doesn't specify the supported *payment types*.

`currency:XBT=no` - This denotes the Bitcoin *currency* **is not** generally accepted.

### Strongly recommended tags

The following tags drive the behavior of our apps and so please be as specific as you can when tagging.

`payment:onchain=yes` - Denotes that on-chain payments *are* accepted.

`payment:onchain=no` - Denotes that on-chain payments *are not* accepted.

`payment:lightning=yes` - This denotes that Lightning payments *are* accepted.

`payment:lightning=no` - This denotes that Lightning payments *are not* accepted.

`payment:lightning_contactless=yes` - This denotes that NFC Lightning payments *are* accepted.

`payment:lightning_contactless=no` - This denotes that NFC Lightning payments *are not* accepted.

`survey:date=yyyy-mm-dd` - This helps mappers know how current the data is. You should verify all other data if you are adding Bitcoin tags to an existing location. Please use the correct ISO date format as shown, and not the American format!

### Legacy Tags

`payment:bitcoin=yes` - This is a [very popular legacy tag](https://taginfo.openstreetmap.org/tags/payment:bitcoin=yes#overview) implying both `currency:XBT=yes` and `payment:onchain=yes`. You should remove the `payment:bitcoin=yes` tag when adding the `currency:XBT=yes` tag.

`currency:BTC=yes` - This is a [a less popular legacy tag](https://taginfo.openstreetmap.org/tags/currency:BTC=yes#overview), although you should remove it when adding the `currency:XBT=yes` tag.

We still search for these legacy tags for general display in the apps, but we won't be specific on the payment types supported. You should really removing them when updating with the current tagging rules.

Here is the [full list](https://data.btcmap.org/legacy-nodes.html) of the legacy places and you are encouraged to verify them. Clicking on any place in that list will open the [OSM iD editor](https://learnosm.org/en/beginner/id-editor/#the-id-editor). If the place still exists, modify it using the guidance above. If the place doesn't exist, you can remove it from OSM. In a case when a place still exists but no longer accepts bitcoins, simply remove the `payment:bitcoin=yes` tag.

### Other OpenStreetMap tags

OpenStreetMaps is an incredibly flexible platform with tags for a variety of different features.

Here are some useful links that may be useful for your location:

* [Food / Cuisine](https://wiki.openstreetmap.org/wiki/Key:cuisine)
