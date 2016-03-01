#### Wiki
* [Features](https://github.com/coomar2841/android-multipicker-library/wiki/1.-Features)
* [Picking Images](https://github.com/coomar2841/android-multipicker-library/wiki/2.-Picking-Images)
* [Picking Videos](https://github.com/coomar2841/android-multipicker-library/wiki/3.-Picking-Videos)
* [Picking Files](https://github.com/coomar2841/android-multipicker-library/wiki/4.-Picking-Files)
* [Picking Audios](https://github.com/coomar2841/android-multipicker-library/wiki/5.-Picking-Audio)
* [Handling incoming shares](https://github.com/coomar2841/android-multipicker-library/wiki/6.-Handling-incoming-shares)

#### Runtime Permissions

The library uses two permissions which should be granted at runtime for devices running Android 6.0 and above. These permissions are: `WRITE_EXTERNAL_STORAGE` and `READ_CONTACTS`. Your app should handle the job of granting these permissions.

#### Common methods

###### Setting extras

The values will be directly passed to the target application. You should use this to take advantage of specific applications. Ex, some applications support cropping or editing the image before they give you the final image.

`public void setExtras(Bundle extras);`

####### Setting cache location

Set the cache location for the intermediate files by passing a `CacheLocation`.

`public void setCacheLocation(int cacheLocation);`
