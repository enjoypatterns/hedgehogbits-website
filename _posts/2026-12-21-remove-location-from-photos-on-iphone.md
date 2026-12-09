---
title: "How to remove location from a photo on iPhone"
description: >-
  iPhone photos record where they were taken. How to check a photo, share it without
  its location, remove it from photos you keep, and stop the Camera adding it.
tags: [privacy, how-to, iphone]
image:
  path: /assets/blog/sending-photo-without-location-pin-social.jpg
  width: 1200
  height: 630
  alt: "Illustration of a man putting a photo into an envelope, with a small map pin left behind on his desk."
---

If your iPhone's Camera can use your location, every photo you take quietly records where you were standing. That's handy when you're hunting for holiday pictures on a map. It's less welcome when the photo of a sofa you're selling, taken in your living room, goes to a stranger.

The location isn't printed on the picture. It travels inside the file, so the person you send it to won't notice it unless they look. If they do, Apple says they "may be able to access the location metadata and learn where it was taken". This post is about that hidden location. Sharing where you are with people is a different setting, covered in [who can see my location on iPhone]({{ site.baseurl }}{% post_url 2026-12-02-who-can-see-my-location-on-iphone %}).

<figure>
  <img src="{{ '/assets/blog/sending-photo-without-location-pin.webp' | relative_url }}" width="1344" height="756" alt="Illustration of a man at a home desk sliding a printed landscape photo into a teal envelope. A small teal map pin stands on the desk beside his phone, left behind.">
</figure>

## The short version

When you share, tap **Options** at the top of the share sheet and turn off **Location**. To take the location out of a photo you keep, tap **More** (•••) and set its location to **No Location**. To stop new photos recording it at all, set the Camera's Location Services to **Never**.

## What a photo records

When the Camera app can use Location Services, Apple says the coordinates where a photo or video is taken "are embedded into each photo and video" ([Apple's guide](https://support.apple.com/guide/personal-safety/manage-location-metadata-in-photos-ips0d7a5df82/web)). A photo taken at home carries the coordinates of your home.

Location isn't the only detail. According to Apple, sharing a photo includes "its associated metadata, such as date and time, location, device, and captions" ([Apple's guide](https://support.apple.com/guide/iphone/share-photos-and-videos-iphf28f17237/ios)).

### How to check a photo

Open the photo in **Photos** and swipe up, or tap the **Info** button (ⓘ). If it has a location, you'll see where it was taken ([Apple's guide](https://support.apple.com/guide/iphone/see-photo-and-video-information-iph0edb9c18f/ios)). To see every photo that has one, tap **Collections**, then **Map**.

Screenshots are different: they don't come from the camera, so they usually have no location. [What your screenshots give away]({{ site.baseurl }}{% post_url 2026-11-27-what-your-screenshots-give-away %}) covers what they show instead.

## Share a photo without its location

This is the step most people need, and it leaves the photo in your library as it is.

1. In **Photos**, open the photo, or tap **Select** and choose several.
2. Tap **Share**, then tap **Options** at the top.
3. Turn off **Location**, then close Options.
4. Check that the top of the share sheet now says **Location Not Included**, then choose how to send it.

Leave **All Photos Data** off: the Options screen says it sends original-quality files with "metadata like location".

The switch only covers the location, not the other details above. To remove those too, our free [photo metadata remover]({{ '/tools/photo-metadata-remover/' | relative_url }}) shows them and saves a clean copy, in your browser, without uploading the photo.

## Remove the location from photos you keep

You can also take the location off the photo in your library. Apple suggests this if you're "concerned about someone having access to the location metadata".

1. Open the photo in **Photos** and tap **More** (•••).
2. On iOS 27, tap **Adjust Info**, then **Adjust Location**. On iOS 26 and iOS 18, tap **Adjust Location**.
3. Tap **No Location**.

To change several at once, tap **Select**, choose the photos, then follow the same steps ([Apple's guide](https://support.apple.com/guide/iphone/see-photo-and-video-information-iph0edb9c18f/ios)).

Photos keeps the original location, though: **Revert**, in the same place, brings it back, so anyone who can open your photo library can undo it.

If you keep private photos in Hedgehog Bits, its free [Remove Location & Details]({{ '/features/' | relative_url }}#remove-location-and-details) setting takes the location, date and camera details out of photos and videos as you add them.

## Stop new photos recording where you are

Apple says location "can be collected only if your Camera app has access to Location Services" ([Apple's guide](https://support.apple.com/guide/personal-safety/manage-location-metadata-in-photos-ips0d7a5df82/web)). To turn it off, go to **Settings → Privacy & Security → Location Services → Camera** and choose **Never**.

Photos you've already taken keep their location, so use the steps above for those. New photos won't appear in the **Map** collection, and Photos can't find them by where they were taken. Other camera apps need their own permission, listed in the same place.

Apps you've let into your photo library are a separate question: see [which iPhone apps can see your photos]({{ site.baseurl }}{% post_url 2026-11-29-which-iphone-apps-can-see-your-photos %}).

## Related

- [Who can see my location on iPhone? How to check]({{ site.baseurl }}{% post_url 2026-12-02-who-can-see-my-location-on-iphone %})
- [Which iPhone apps can see your photos and location?]({{ site.baseurl }}{% post_url 2026-11-29-which-iphone-apps-can-see-your-photos %})
- [Are deleted photos really gone on iPhone?]({{ site.baseurl }}{% post_url 2026-12-11-are-deleted-photos-really-gone %})
- [See and remove the location in your photos]({{ '/tools/photo-metadata-remover/' | relative_url }})
