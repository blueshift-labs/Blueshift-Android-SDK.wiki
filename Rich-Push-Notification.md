The Blueshift Android SDK supports rich push notifications with contents like single image, animated carousel and non-animated carousel in addition to the basic notification contents.

## Notification Image
Starting from Android 4.1, the platform supports notification with image shown under the basic notification layout when expanded.

The images are shown using the `bigPictureStyle` of notification builder. This requires image with an aspect ratio 2:1 to have a better visibility. Any image with a different aspect ration will be cropped and fit to the container.

> Recommended size: 400x200