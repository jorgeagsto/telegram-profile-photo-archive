# Profile Photo Archive — Telegram for Android

Hide old profile photos without deleting them, and bring them back whenever you want.

Today an old profile photo can only stay on your profile or be deleted forever. Stories already solved this with **Archived Posts**. This concept gives profile photos the same option: an **Archive** action, plus an **Archived Photos** tab right next to Posts and Archived Posts.

<p align="center">
  <img src="media/preview.gif" width="300" alt="Profile Photo Archive demo">
</p>

**Full demo video:** [media/demo.mp4](media/demo.mp4) (22 s, recorded on a Galaxy A56 running this patch).

| Archived Photos tab | Archive any photo | Even your main photo | Restore in one tap | Only you can see them |
|---|---|---|---|---|
| ![](media/step1.png) | ![](media/step2.png) | ![](media/step3.png) | ![](media/step4.png) | ![](media/step5.png) |

## How it works

- **Archive** is a new item in the ⋮ menu of your own profile photos, next to *Set as Main*, *Save to Gallery* and *Delete*.
- The **Delete** confirmation also offers **Archive**, so a photo isn't lost by mistake.
- An archived photo disappears from your profile for everyone. A bulletin confirms it and offers **Undo**.
- If you archive your **main photo**, the next photo becomes the main one automatically.
- The **Archived Photos** tab appears only on your own profile and shows the archived photos in a grid. Tapping one offers:
  - **Open**, to view it full screen;
  - **Restore to Profile**;
  - **Restore as Main Photo**;
  - **Delete Permanently**, with a confirmation.
- Archived photos are private. Only you can see them.

## Implementation

This is working code against **[DrKLO/Telegram](https://github.com/DrKLO/Telegram) 13.4.6**, commit [`4a0740d`](https://github.com/DrKLO/Telegram/commit/4a0740dc2a41e53bbb563eee9dafdcf3999bb8d7). Everything is in [`changes.patch`](changes.patch): 7 files, about 780 added lines.

| File | Change |
|---|---|
| `messenger/ProfilePhotoArchive.java` | **New.** The archive itself: archive, restore, restore as main, delete permanently, plus the proposed API calls. |
| `ui/Components/ArchivedPhotosAdapter.java` | **New.** The Archived Photos grid, its actions, and the bulletins. |
| `ui/Components/SharedMediaLayout.java` | New `TAB_ARCHIVED_PHOTOS` tab, shown only on your own profile. |
| `ui/ProfileActivity.java` | **Archive** in the photo ⋮ menu and in the Delete dialog. Bulletin positioning fix. |
| `messenger/MessagesController.java` | Archived photos are left out of your own photo list. |
| `messenger/NotificationCenter.java` | `profilePhotoArchiveUpdated` event. |
| `res/values/strings.xml` | 20 new English strings. |

### Proposed server API

A true archive needs one server-side flag: "hidden from the profile, but kept". The patch already contains these three methods (`ProfilePhotoArchive.java`), with constructor IDs computed as the CRC32 of each schema line:

```tl
photos.archiveProfilePhoto#3b105159 id:InputPhoto = Bool;
photos.unarchiveProfilePhoto#232a4085 flags:# set_main:flags.0?true id:InputPhoto = photos.Photo;
photos.getArchivedProfilePhotos#5d7b6b62 offset:int limit:int = photos.Photos;
```

`photos.getUserPhotos` would skip archived photos for everyone, the owner included.

### Running it today

The server doesn't have these methods yet, so `ProfilePhotoArchive.SERVER_SUPPORT` is `false`. In that mode the app **simulates the server on the device**:
- archived photos are kept locally and filtered out of your own photo list;
- changing the main photo uses the existing `photos.updateProfilePhoto`;
- **Delete Permanently** uses the existing `photos.deletePhotos`.

When the server API exists, flipping `SERVER_SUPPORT` to `true` routes every action through the methods above, with no UI changes. Note that in simulation mode, other people still see the archived photos, because only your device hides them.

## Try it

```bash
git clone https://github.com/DrKLO/Telegram.git
cd Telegram
git checkout 4a0740dc2a41e53bbb563eee9dafdcf3999bb8d7
git apply /path/to/changes.patch
```

Then build as usual. You need your own `APP_ID` / `APP_HASH` in `BuildVars.java`, and your own `google-services.json`. Use a secondary account for testing.

## Notes

- The demo account, **Emma Carter / +1 (555) 010-2468**, is fictional. The name and number were shown with a display-only override that is **not** part of the patch.
- The demo photos are free-license landscapes from [Unsplash](https://unsplash.com/license), served by [Picsum](https://picsum.photos).
