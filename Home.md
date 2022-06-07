_The goal of this wiki is to demonstrate configurations easier, while updating the existing code base & docker container._

_This fork will consistently pull updates from the upstream repo by [jrudess](https://github.com/jrudess) when available, while implementing various fixes and patches to provide this version/docker image a more up-to-date experience._

# About StreamDVR
**StreamDVR can be useful for streamers who wish to have a remote backup server/device.** This package helps record your favorite live streamers while you are away.

**No need to miss a broadcast!**

The maintainer of this fork assumes no responsibility for downloaders use cases. It is worth noting that [Time-shifting is not a crime](https://en.wikipedia.org/wiki/Sony_Corp._of_America_v._Universal_City_Studios,_Inc.).

* Use either `ffmpeg` or `streamlink` to record to `ts`-containers
* Automatically convert recordings to `mp4` or `mkv`
* Run custom post-process scripts after conversion to...
    * upload to cloud storage
    * generate thumbnail previews
    * do anything you want
* Supported sites out of the box:
    * Twitch
    * YouTube
    * Pixiv
    * Picarto
* See `Adding new plugins` to use StreamDVR with other sites that are supported by `youtube-dl` or `streamlink`.

## Credits
* StreamDVR Software (This Repo, Forked)
  * https://github.com/jrudess/streamdvr
* Dockerfile
  * https://ghcr.io/purrsevere/streamdvr